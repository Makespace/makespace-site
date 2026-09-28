# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The public website for Makespace, a 24/7 makerspace in Cambridge (UK). A Hugo static site with a
single bundled theme (`themes/makespace/`) written specifically for this site — the theme is not
shared with anything else, so edit it directly rather than overriding it from the project root.

Alongside it, `main.go` is a small Go server that serves what Hugo renders. GitHub Pages could do
that job; the server exists because "create a PR to add new content" is moving off a Google Form and
onto the page, which needs somewhere to run a handler.

## Commands

```sh
hugo server                                       # dev server, http://localhost:1313/
hugo --gc --minify                                # production-ish build into public/
npx -y pagefind@1.5.2 --site public               # ...then the search index, over what it rendered

docker build --target artifact \
  --output type=local,dest=public .               # same build in Docker, exported to public/

go test ./...                                     # the server's tests
go run . -dir public                              # serve a rendered site, http://localhost:8080/
SUBMIT_CODEWORD=... GITHUB_CLIENT_ID=... \
  GITHUB_PRIVATE_KEY="$(cat key.pem)" \
  go run . -dir public                            # ...with submissions enabled
docker build -t makespace . && \
  docker run -p 8080:8080 makespace               # render and serve, as deployed
```

Every build needs network access, because Hugo fetches the photos as it renders. No credentials
are involved any more — the bucket is public.

There is no linter and no package.json. `go test ./...` covers the server; nothing tests the site
itself. On every push to `main`, CI runs the Go tests, builds the `serve` stage through the
`Dockerfile` — that is where the Hugo and Pagefind versions are pinned, not in the workflow — pushes it to
`registry.fly.io/makespace-site` tagged with the commit SHA, and releases it with
`flyctl deploy --image`. Passing `--image` skips flyctl's own build, so what CI tested is exactly
what runs.

GitHub Pages is no longer a deploy target. The `artifact` stage stays because exporting `public/`
locally is still useful, but nothing in CI uses it.

Two caches sit behind that build, and they are not the same thing. `cache-from`/`cache-to:
type=gha` preserve BuildKit *layers*, which skips the render entirely when nothing changed. Hugo's
resized images live in a `--mount=type=cache`, whose contents no cache exporter carries, so
`buildkit-cache-dance` shuttles them between the mount and an `actions/cache` entry — without it,
every content edit re-encodes every photo.

## Deployment

The app is `makespace-site` in the `makespace-cambridge-ltd` org, region `lhr`, one shared-cpu-1x
machine with 512 MB. It is live at **https://makespace-site.fly.dev/**. `fly.toml` holds the
service definition; the health check hits `/healthz`, and an idle machine suspends rather than stops,
so a cold request resumes in milliseconds instead of booting.

**It was two machines until 31 August 2026.** The site is static and the machine suspends when idle,
so the second one bought nothing but a second thing to fall behind: it was still on release v26
while the live one was on v27, which is how it was chosen for destruction. `flyctl scale count 2`
puts it back. Note `fly.toml` says nothing about how many machines there are — count is machine
state, not configuration, so a `[[vm]]` block does not restore one.

Deploys need `FLY_API_TOKEN` — a Fly deploy token, already set as a repository secret — and nothing
else. `flyctl auth docker` turns the same token into registry credentials.

Two things about building the image are load-bearing, both learned by breaking them:

- **Fly machines are x86.** An arm64 image pushed from an Apple Silicon laptop is refused at release
  time with "does not support amd64 architecture", so the workflow pins `platforms: linux/amd64`.
- **Neither build stage runs under emulation.** Both are `FROM --platform=$BUILDPLATFORM`, and the
  server is cross-compiled with `GOOS`/`GOARCH` from `TARGETOS`/`TARGETARCH`. Rendered HTML is
  architecture-neutral, so Hugo has no reason to be emulated; the Go toolchain *cannot* be, as it
  panics under QEMU with "hash of unhashable type" before it compiles anything.

**DNS still points makespace.org at GitHub Pages.** Until that changes and `fly certs add` issues a
certificate, the Fly deployment is only reachable on its `.fly.dev` name, and the canonical site is
still the old static one. Because of that the site is **built with `baseURL =
https://makespace-site.fly.dev/`** — building with the real domain would emit absolute links, feeds
and a sitemap pointing at a different site. That value is set twice, in `hugo.toml` and as the
`HUGO_BASEURL` default in the `Dockerfile` (CI passes no build-arg, so the default is what ships).
Both change together when the domain moves.

## The server

`main.go` is deliberately small: a `http.FileServerFS` over the rendered site, plus middleware. New
routes go on the mux in `newHandler`, which is also what the tests drive.

- Cache headers key off the filename. Hugo content-addresses fingerprinted CSS
  (`main.<hash>.css`) and resized images (`<name>_hu_<hash>.jpg`), and those get a year of
  `immutable`; pages and feeds get `no-cache` and revalidate to a 304; everything else gets an hour.
  The search bundle is split the same way but on Pagefind's own spelling of a content hash — see
  Search below, where the split is load-bearing rather than tidy.
- It serves the site's own `404.html` when Hugo renders one. It does not today — there is no 404
  template in the theme — so the wrapper is dormant and net/http's plain-text default shows instead.
- `-dir` (or `SITE_DIR`) points at the rendered site, `-addr` (or `PORT`) at the listen address. The
  site is read from disk, not embedded, so `go build` works in a fresh clone with no `public/`.
- The final image is `distroless/static:nonroot`, `static` rather than `scratch` for the CA bundle
  the GitHub API calls need.

## Submissions: form → bucket → pull request

There are two forms, both plain HTML posting multipart to the Go server, which answers with a
rendered page either way so they work with JavaScript off. They share everything in `submit.go` —
codeword, photo pipeline, pull request — and differ only in what identifies the post:

| | route | page | writes to | slug defaults to |
|---|---|---|---|---|
| A project | `POST /submit` | `content/submit.md` → `submit-make.html` | `content/makes/` | the title |
| Photos | `POST /submit/photos` | `content/add-photos.md` → `submit-photos.html` | `content/photos/` | `photos-<hash>` |
| A writeup | `POST /submit/writeup` | `content/add-writeup.md` → `submit-writeup.html` | `content/writeups/` | the title |

Both carry author, licence, notes and an **optional slug**. Files are named
`YYYY-MM-DD-<slug>.md`, dated the day they were submitted so a directory listing reads
chronologically; the front matter then sets `slug:` so that date does not also end up in the URL.

The photos form asks for as little as possible: no title (the handler writes the date as the title,
`1 August 2026`) and no date (it defaults to today, and a reviewer can correct the front matter in
the pull request). With no slug given it is named after a hash of its first photo, which is what
keeps two sets posted on the same day apart.

A writeup is the one kind where the words are the point, so it inverts the other two: the body is
required and photos are optional. With no photos the front matter omits `images` entirely rather
than carrying an empty list, and `layouts/writeups/single.html` puts the text above the pictures
rather than below.

`layouts/photos/single.html` and `layouts/writeups/single.html` render the results; neither section
exists until something is merged into it.

**A field that is not `required` says `(optional)` in its label**, following GDS's
[question pages pattern](https://design-system.service.gov.uk/patterns/question-pages/): most fields
are required, so marking the few that are not is shorter than marking the rest, and it puts the fact
where someone reading the label finds it rather than in hint text they may skip. That makes the
label and the `required` attribute two spellings of the same thing — change one and change the
other. The hint below then says what the field is *for*, never that it is optional again.

**The file inputs are enhanced with [Dropzone](https://www.dropzone.dev/), which never uploads
anything.** It is used purely as a picker: `assets/js/dropzone-init.js` copies whatever it collects
into the form's own `<input type="file">` and the form posts normally. Letting Dropzone POST for
itself would mean a second submission path on the server, a second set of validation and a second
response to render, for a drag-and-drop box. With scripting off none of it runs and the plain input
is still there — which is why the input is hidden rather than removed, and why its `required`
attribute is stripped when the enhancement takes over (a browser will not submit a form whose
invalid field it cannot focus).

Two things to know if you touch it. Dropzone's `addedfile` event fires *before* it decides whether
it accepts the file, so `getAcceptedFiles()` is empty at that point — the script keeps its own list
and drops entries again on `removedfile` and `error`. And the library is pinned to **6.0.0-beta.2**:
that is what dropzone.dev documents and what npm's `latest` resolves to, but it has not been
released since 2021. The stable line is 5.9.3. Both the script and its CSS are fetched at build time
and served from this site, so visitors make no request to a CDN, and the CSS only loads on pages
whose layout name starts with `submit`.

**Dropzone's stylesheet is linked *before* the site's own, unlike everything else fetched at build
time.** Left as it draws itself the drop area is a thin, rounded, 150px-deep box beside a column of
2px square ds controls, so `main.css` restyles it to match — and both files spell the selector
`.dropzone`, which ties on specificity and breaks on source order. Loading ours second is what makes
the override possible without inventing a class or an `!important`.

The flow, and why each part is the way it is:

- **Photos are re-encoded, never stored as sent** (`image.go`). That strips EXIF, which on a phone
  photo carries the GPS position of whoever took it — and this bucket is public. The catch is
  orientation: phones store the sensor image unrotated and record the rotation in EXIF, so stripping
  the tag naively lays every portrait photo on its side. `applyOrientation` bakes the rotation into
  the pixels first. Re-encoding also proves the bytes really are an image before they get a URL.
- **Keys are `<slug>-<NNN>-<sha256>.<ext>`** — `a-very-nice-shelf-001-<hash>.jpg` — so a bucket
  listing says which post a photo belongs to and in what order it was attached. The hash is what
  matters mechanically: a key never points at different bytes later, which is what justifies
  `immutable` caching on both the object and the site's own responses. It costs the one thing a bare
  content hash gave free, though — the same photo on two posts is now stored twice under two names.
- **`go run . -upload -slug <slug> photo.jpg …`** puts photos in the bucket by hand and prints
  pasteable front matter. It goes through the same `normalisePhoto` and `photoKey` as the form
  rather than uploading the file as-is: uploading raw would publish the camera's EXIF, and would
  produce a key the form would never generate for the same image.
  `TestUploadFilesAgreesWithTheFormOnKeys` is what keeps those two paths honest.
- **Photos are uploaded before the pull request exists.** A submission that is never merged still
  leaves objects in a public bucket. They are unreferenced and anonymous listing is denied, but they
  are not secret. This is inherent to serving photos from a public bucket at build time.
- **The PR is four REST calls** (`github.go`): read the base ref, create a branch, PUT the markdown
  through the contents API, open the PR. Photos are not committed; the markdown only names them.
  The branch carries a timestamp so two submissions of the same title do not collide, while the
  committed file keeps the clean slug — that name becomes the page's URL.
- **Identity is a GitHub App, not a PAT.** The server holds a private key and mints installation
  tokens that last an hour, scoped to this repo and revocable by uninstalling the app. The JWT is
  assembled by hand in `appJWT` — two base64 segments and an RS256 signature, no library.
- **The installation ID is discovered, not configured.** `GET /repos/{owner}/{repo}/installation`
  with the app JWT returns it, and it is cached for the life of the process. Three identifiers are
  easy to confuse here: the *client ID* names the app and is what `iss` carries; the *app ID* is an
  older numeric spelling of the same thing, which this server does not use; the *installation ID*
  names where the app is installed, and is the one the token endpoint needs. Only the first has to
  be configured.

**The licence is on the post, not the make.** The form offers a Creative Commons choice that covers
the words and photos on the page — a physical object is not what a copyright licence applies to, and
the form says so, because that is exactly what people get wrong. It lands in front matter as
`params.license: 'cc-by-sa-4.0'` and renders through `_partials/license.html`.

Ids are **SPDX identifiers**, cased as SPDX cases them, so a post says `license: 'CC-BY-4.0'` rather
than a spelling of our own that tools would have to be taught. The default is CC BY 4.0, marked
`default = true` in the data file rather than being "whichever is listed first", so reordering the
list for presentation cannot quietly change what most posts are licensed under.

Each entry also names a `badge`: the key of Creative Commons' own button in the bucket. The badge
goes through `_partials/photo.html` like any other image, so it inherits the same rules — a badge
that has not been uploaded warns and is skipped, an unreachable bucket fails the build — and it is
served from this site rather than creativecommons.org, so nobody is tracked for reading a page.
Being SVGs they are published as-is; 120×42 is their native size.

**The badge is not a link, and its `alt` is empty**, for the reason the footer logo is not a link:
the sentence beside it already links the same URL, and two links to one place are two identical
entries in a screen reader's links list. It *was* a link, which had a second, visible cost — the
badge is `display: block`, so the `[ext]` marker `main.css` puts after an external link had no text
to follow and wrapped onto the line below, orphaning a `[ext]` in front of "The words and photos on
this page…". Anything that makes it a link again brings that marker back.

Putting them there is a one-off, and needs Tigris write credentials:

```sh
base=https://creativecommons.org/wp-content/themes/vocabulary-theme/vocabulary/svg/cc/license_badges/big
for pair in by:by by_sa:by-sa by_nc_sa:by-nc-sa by_nc:by-nc by_nd:by-nd by_nc_nd:by-nc-nd cc_zero:cc-zero; do
  curl -fsSo "/tmp/${pair##*:}.svg" "$base/${pair%%:*}.svg"
  go run . -upload -key "licenses/${pair##*:}.svg" "/tmp/${pair##*:}.svg"
done
```

`-key` stores one file byte for byte under a key you choose, skipping `normalisePhoto` — re-encoding
an SVG as a JPEG would be nonsense. It is for the site's own furniture only; unlike a photo's key it
is not content-addressed, so it can be overwritten when CC redraw a badge, and it is not safe to
cache forever.

The licence list lives twice and has to stay in step: `data/licenses.toml` drives the form's
options, the rendered link and the badge; `licences` in `submit.go` is the allowlist the server
validates against, because the data file is not in the server image and an unvalidated id would be
written straight into front matter. `TestOfferedLicencesAreAccepted` reads the TOML and fails if the
two drift. Adding a licence means editing both. Pages written before the form existed carry no licence and render nothing, as
does an id the data file does not know.

**The gate is a shared codeword, not authentication.** The form carries a `codeword` field, compared
against `SUBMIT_CODEWORD` with `subtle.ConstantTimeCompare` before anything else is read — so a
wrong one costs no uploads and no API calls, and answers 403. It keeps drive-by bots out and does
nothing else: anyone holding it can submit under any name, so the `name` field that fills in
`members` is a claim rather than a verified identity. Review of the pull request is what actually
gates publication.

The codeword lives in the environment because this repository is public; committing it would
publish the thing it guards. Rotating it is `fly secrets set SUBMIT_CODEWORD=…`, which rolls the
machines automatically.

Runtime configuration, all Fly secrets: `GITHUB_CLIENT_ID`, `GITHUB_PRIVATE_KEY` (PEM, newlines
intact), `SUBMIT_CODEWORD`, plus `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` for *write* access to
the bucket. Optional overrides: `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_BASE_BRANCH`, `BUCKET_NAME`,
`AWS_ENDPOINT_URL_S3`, `AWS_REGION` (defaults to `auto`, which is what Tigris wants — without a
region the SDK fails inside endpoint resolution with "region was not a valid DNS name", naming
nothing useful). With any of the three required values unset the server still serves the site and
both submission routes answer 503.

**The Fly app has no Tigris write credentials set yet**, so uploads answer 502 until
`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` are added to its secrets. The failure is slow as
well as unhelpful: with no credentials anywhere the SDK spends five seconds trying EC2 instance
metadata before giving up.

Failures are split by whose problem they are: a file that is too large, not an image, or too many
megapixels is 400 and names the file, because the member can fix it; a bucket that will not accept
the upload is 502 and says to try again, because blaming their photo for a storage outage would send
them off fixing the wrong thing.

## Photos live in object storage, not git

Photos live in the Tigris (Fly.io) bucket `makespace-content`, which is **public**: objects are
readable by anyone at `https://makespace-content.fly.storage.tigris.dev/<name>`, though
anonymous bucket *listing* is still denied. Nothing is synced to disk. Content front matter
references photos by bare filename (`params.images: ["8748039701.jpg"]`) and
`_partials/photo.html` turns that into a `resources.GetRemote` against `params.photoBaseURL` from
`hugo.toml`. Resizing works on the fetched resource exactly as it did on a local one.

Only the resized derivatives are published; originals never land in `public/`, so output is smaller
than it used to be. Fetched originals are cached in Hugo's `getresource` filecache under
`:cacheDir`, which in the container is the same `/cache` mount the resized images use — so CI's
cache dance covers downloads and encodes together.

Four things go through `_partials/photo.html`: the home page quilt, `_partials/photo-gallery.html`
(the photo grid on a make, a photo post or a writeup), `_partials/share-button.html` (the photo it
attaches to a share), and the `{{< image name="..." >}}` shortcode for dropping a photo part-way
through a page's markdown. Anything else that wants a bucket photo should use it too.

**The grid itself is one partial for all three sections.** `photo-gallery.html` takes the page and
reads `params.images`, so a make, a photo post and a writeup render their photos identically; the
three templates carried three copies of that markup until this existed, which is three places to
fix anything wrong with it. It resolves the whole list before drawing anything, so a page whose
photos are all still missing from the bucket renders no grid at all rather than an empty one.

**The share button is one partial for the same three sections**, `_partials/share-button.html`,
which takes the page and calls `navigator.share` with its title, its URL and the first of its
photos. What it attaches is the resized copy the page already publishes, not the original — nothing
publishes an original — and a page whose photos are all still missing from the bucket, or a writeup
that has none, shares title and URL alone. It only ever offers the first photo: the Web Share API
takes a list, but a phone's share sheet handed a dozen images is a different feature from a share
button. The button carries `needs-js` because `navigator.share` is the whole of what it does.

**The grid is a [PhotoSwipe](https://photoswipe.com/) album** (5.4.4, in `_partials/photoswipe.html`
with its stylesheet in `_partials/head/photoswipe-css.html`). Every tile is an anchor to a larger
copy of the same photo, carrying `data-pswp-width`/`data-pswp-height` because the viewer sizes and
places the image before it has loaded and cannot ask the file. The anchor is the fallback as well as
the hook: with scripting off, clicking a photo opens that larger copy in a new tab, which is what
someone clicking a photo wanted anyway. That makes `.make-photo` a link rather than the `div` it
was, so `main.css` turns off the underline ds gives every link — with nothing but an image inside
it, the rule would draw a line under the picture with no text near it.

Three things about it are worth knowing.

The tile is 1000px wide as before; **the viewer's copy is capped at 2000px, and a photo narrower
than that is resized to the width it already has.** Hugo does not upscale, so that costs one
re-encode and keeps the invariant above — no original is ever published.

**It is an inline `<script type="module">`, not the two `<script src>` tags Dropzone gets.**
PhotoSwipe 5 ships ES modules only, with no UMD build, and the URLs it imports are content-hashed,
so they are not known until the build runs. The lightbox will dynamically import the viewer from a
path if `pswpModule` is a string; handing it the module object instead means both URLs are resolved
from the template and there is no second path to get wrong. The cost is that neither module can
carry `integrity` — `import` does not check SRI — where the stylesheet, being a plain `<link>`, can.

**The version is written in both partials and they have to agree**: a stylesheet from a different
release than the script is a viewer with pieces missing. Both files are fetched at build time and
served from this site, like Dropzone's, so a visitor makes no request to a CDN. `head.html` pulls
the stylesheet in only on pages with `params.images`, and before the site's own for the same reason
Dropzone's goes there.

The partial treats the two failure modes differently, and the distinction is the point:

- **404 → warn and skip.** The photo has not been uploaded yet. The make renders without it: no
  quilt tile, no photo block, and the Web Share button falls back to title and URL. Quiet, so watch
  the build log — a page that has lost its photos otherwise looks like a styling bug.
- **Anything else (403, DNS, connection refused) → `errorf`, which fails the build.** If the bucket
  goes private or unreachable, that must not deploy as a photo-less site.

That second rule has teeth. Immediately after the bucket was switched to public some edges still
answered 403 while others answered 404, and builds failed until it propagated — a minute or two.
`fly storage status makespace-content` shows the flag; `curl -o /dev/null -w '%{http_code}'`
against any missing key tells you what the edge actually thinks.

**One `curl` is not enough to tell you it has propagated**, and this is the part that wastes time:
during the switch, edges disagree, so a single request that returns 200 proves nothing about the
next one. Immediately after `makespace-content` was made public, ten requests for the same key came
back 200 six times and 403 four times, while the build — which fetches each photo once and treats
one 403 as fatal — kept failing. Loop the check until *every* request agrees before rebuilding:

```sh
for i in $(seq 1 15); do curl -so /dev/null -w '%{http_code}\n' "$url"; done | sort -u
```

Then, once the edges do agree, **the build fails one more time and needs `--ignoreCache` once to
clear it**: Hugo's `getresource` cache has stored the 403s from the builds that ran during the
switch, and that cache never expires. Both failures print the same message, and the build *time*
is what tells them apart — ~60ms is a cached failure, ~500ms means it really refetched and the edge
really said no. One `hugo --gc --minify --ignoreCache` refetches and rewrites the cache with the
successes, after which the plain command is clean again.

Worth knowing for CI, which runs the plain command: the `getresource` cache lives under `:cacheDir`,
the same `/cache` mount `buildkit-cache-dance` carries between runs, so a cached 403 would survive
into later builds there too.

The bucket name is written in three places that must agree: `params.photoBaseURL` in `hugo.toml`,
which is what the build reads; the `BUCKET_NAME` default in `main.go`, which is what the submission
form writes to; and `data/licenses.toml`'s badge keys, which are relative to the same bucket. An
older bucket, `makespace-site-content`, still exists and still holds the photos of the makes that
were removed in `ccbf1a6`; nothing in the site references it. The `makespace-site-content` strings
left in `storage_test.go` and `upload_test.go` are fixtures each test compares against itself, not
configuration.

`assets/` is no longer part of the build at all. It stays in `.gitignore` so stray photos cannot be
committed. `resources/` (Hugo's resized derivatives) is gitignored too and regenerates on demand; it
used to be committed, and the history was rewritten to drop it along with the one photo that had
been committed to `assets/`, taking the repo from 9.26 MiB to ~51 KiB.

## Search

Search is [Pagefind](https://pagefind.app/docs/), and the thing to understand first is that it reads
the *rendered* site. It walks the HTML Hugo has already written, builds an index next to it, and
ships the WASM that searches it and the components that draw the results. So it cannot be a Hugo
step: what it indexes does not exist until Hugo has finished. Every build is two commands, and the
second one is easy to forget.

```sh
hugo --gc --minify                     # writes public/
npx -y pagefind@1.5.2 --site public    # writes public/pagefind/
```

`hugo server` runs the first and not the second, so **search does not work under the dev server** —
`/search/` renders its heading and its intro and then nothing, because the components it asks for
are 404. Build to `public/` and serve that with `go run . -dir public` to try search locally. In
Docker it is its own stage, `search`, between the render and the two stages that publish the site;
`artifact` and `serve` both copy from it, so nothing ships an unindexed site by accident.

The version is pinned in the `Dockerfile`, and it pins two things at once: the index format and the
components that read it. They come out of the same binary, so they cannot disagree — which is the
argument for `npx pagefind@<version>` over vendoring the JavaScript and downloading a release
binary separately.

**`data-pagefind-body` on `<main>` in `baseof.html` is what decides the index**, and it has an
unusual reach: once that attribute appears anywhere on the site, a page *without* it is not indexed
at all. Two things follow. Restricting the index to `<main>` is not merely tidy — the sidebar and
footer are on every page, so indexing whole bodies would make every page a match for the name of
every section and fill the excerpts with navigation. And opting a page out is done by *not* emitting
the attribute, which is what `params.searchIgnore` does; the search page is the only page that sets
it, because a search page in its own results is noise. Anything rendered outside `baseof.html` would
be silently unfindable.

The page itself is `content/search.md` → `layouts/search.html`, and it composes the Component UI's
building blocks — `<pagefind-input>`, `<pagefind-summary>`, `<pagefind-results>` — rather than
`<pagefind-searchbox>` or `<pagefind-modal>`, which are a dropdown and a dialog. This is a page whose
whole job is searching, so the results belong in it. Note the Component UI arrived in Pagefind 1.5.0
and replaced the older Default UI (`pagefind-ui.js`, `new PagefindUI(...)`); that bundle is still
written to `public/pagefind/` and is not what this site uses, so a search-page problem web-searched
into an answer about `PagefindUI` is an answer about the wrong API.

Three things about that page are the kind of detail that costs an hour to rediscover:

- **`<pagefind-config preload>` is there to move the download.** Left alone Pagefind fetches the
  index on the first keystroke; `preload` fetches it as the page loads, which is worth doing on the
  one page that exists to search and nowhere else. Confirm it with the network panel: `pagefind.js`
  and `pagefind-worker.js` should be requested with no interaction at all.
- **`autofocus` on the input cannot work, and the attribute exists, which is the trap.** A module
  script is deferred by definition, so the components run after parsing and the `<input>` they create
  is inserted into a document that has already dealt with its autofocus candidates. Pagefind sets the
  attribute on the element and the browser does nothing with it. There is no fix short of a line of
  our own JavaScript, and a reader who navigated to a search page deliberately does not need the
  cursor moved for them.
- **The links the `<noscript>` offers come from `site.Sections`, not from a list.** Search needs
  JavaScript, and the fallback is "here is everything, browse it" — a list that would otherwise go
  stale the next time a section is renamed.

**Theming goes through the `--pf-*` custom properties, set on the `.search` wrapper rather than on
`:root`.** Both halves of that are deliberate. Pagefind gives every one of its own rules ID-level
specificity on purpose — the `:is(*, #\#)` trick documented at the top of `pagefind-component-ui.css`
— so a selector of ours loses to it and the variables are the only way in. And because Pagefind
declares its defaults on `:root` too, putting ours there would make the outcome depend on which
stylesheet loads second; declaring them on the element the components sit inside wins by proximity
instead, whatever the order. What that buys is a search box with the site's font, ds's type sizes and
no rounded corners or shadows. What it does not reach: the input's border is 1px where every other
control on the site is 2px, because Pagefind exposes the colour and not the width.

**The server caches the bundle in two halves, and the split is load-bearing.** Pagefind
content-addresses the index, the fragments and the meta file, spelling it its own way — a short hash
after an underscore and an extension with an underscore in it, `en-gb_104a5a3.pf_fragment` — so the
regex that matches Hugo's fingerprints matches none of them, which is why `pagefindIndexed` exists
beside it in `main.go`. Those get a year of `immutable`. Everything else under `/pagefind/` gets `no-cache`, and one file
is why: `pagefind-entry.json` names the hashed files by hash and is itself named the same forever, so
cached for an hour it would send a returning visitor to an index that a deploy has already replaced.
Search would be broken for that hour, with a 404 in the console and nothing else to say so.

Deliberately not done: search terms are not carried in the URL, so a search cannot be linked to —
the components do not read a query parameter, and Pagefind's own answer to this is
`pagefind-highlight.js` plus `highlight-param`, which would put a script on every page of the site to
serve the search page. Filters and sorts are indexed as zero because nothing is tagged for them.

## Content model

The content sections, plus the standalone submission pages (`content/submit.md`,
`content/add-photos.md`, `content/add-writeup.md`):

- `content/makes/` — member projects. Uses `params.images` (photo filenames), `members` (list of
  member names) and `params.license`. Rendered by the section-specific `layouts/makes/single.html`;
  anything else falls through to `layouts/page.html`.
- `content/other/` — **the whole of the official Makespace site, as an index.** 34 pages, of which
  nine are the policies and agreements and the rest is everything else that site holds. Ordered by
  `weight` rather than date, because this order is a decision; grouped by `params.group` under the
  headings listed in the section's own `_index.md`. Rendered by `layouts/other/single.html` and
  `layouts/other/section.html`.

  It was called Governance until the name proved narrower than its contents — the blog archive and
  the 2020 PPE pages are not governance in any sense. The section is the **holding place for the
  official site**, so that nothing is lost track of while pages are moved to better homes one at a
  time; as sections grow to receive them, this one should shrink towards nothing.

**`params.legacyUrl` means the official site is still authoritative.** The WordPress site at
`web.makespace.org` is being moved across one page at a time. Until a page has moved, its page here
carries `params.legacyUrl` pointing at the old URL and says so in a notice above its own text.
Moving one across is pasting the rest of the text in and **deleting the field** — the presence of
the field is the only signal, so a page that has been moved but kept the field claims to be a
pointer while carrying the real text. The section listing reads the same field to mark what has not
moved yet. All 34 currently have one.

**The body of each is the opening of the official page, copied from the scrape, not a summary of
it.** Summaries written here were a second thing to keep true: they said what a page was about
while the page itself said something else, and a reader who wanted the words still had to leave. So
each body is the first 200 words or so of the real document — whole blocks, cut at the first one
that would carry it past 240 words, ending in a `…` when there is more. That makes the notice above
it load-bearing, since the text now looks like the document rather than like a description of one.
Two pages have no words to copy: `/health-and-safety-policy/` is an empty page wrapping a Google
Doc, so it keeps the sentence written for it, and `/risk-assessment/` is one link, which is what its
body now is.

The extracts were made by a script over `pages.json` — `convert.py` and `apply.py`, kept beside the
scrape rather than in this repository, since it is a one-off — and the WordPress HTML
needed more care than it looks: `<strong>` is routinely opened in one paragraph and closed in the
next, which is not emphasis markdown can express, and `**bold **word` is not bold at all — so
markers are tracked as open/close pairs, closed at each block boundary and reopened after it, with
the whitespace moved outside them. Re-running it is not a thing to do casually: `training.md` has a
link fixed by hand that the script would write back wrong (WordPress split the anchor mid-word, at
`equipment.makespace.o|rg`).

Because the bodies are extracts rather than blurbs, the index cannot print `.Summary` as it stands —
seventy words of copied text per entry, sometimes opening with a heading, thirty-four times over. So
`other-list.html` runs it through `plainify | truncate 200`, which is about a line each.

Two things follow from the section being an index of somewhere else. `params.group` decides which
heading a page appears under, and the section template renders anything with an unrecognised group
under **Uncategorised** rather than dropping it — a page vanishing from the index over a typo is a
worse failure than a heading that should not be there. That heading was itself "Other" until the
section took the name; a fallback spelled the same as its own section reads as a group rather than
as a mistake. In the sidebar the group is four links and a "More (30)", like every other section —
it used to be `navCollapsed`, a disclosure closed over all 34, and neither the field nor the
mechanism behind it exists any more.

That the official site is a WordPress install is what made the inventory cheap, and is worth
knowing when moving a page: it answers the REST API, so
`curl 'https://web.makespace.org/wp-json/wp/v2/pages?per_page=100'` gives every page's slug, title
and rendered HTML in one request, without crawling. A scrape of all 40 pages sits in
`~/scratch/2026-08-08-web.makespace.org/`.

Six of those 40 are deliberately **not** here: `/` (the old front page), `/my-account/`,
`/mailchimp/` and `/mailchimp-thank-you/` are site plumbing with no content, and
`/policies_rules_and_agreements/` and `/notices/` are hub pages that this section replaces —
indexing them from the index would be circular.

Two more cannot be read through the API at all, because the page body is not where the content is:
`/health-and-safety-policy/` is an empty page with a published Google Doc in an `<iframe>`, and
`/risk-assessment/` is a single link to a Google Sheet. Both need somewhere for their content to
actually go before the field can come off.

`content/studies/` (case studies, front matter `author`) and `content/equipment/` (tools, front
matter `category`, `location`, `status`) were **removed for now** — both the content and their nav
groups. Their archetypes are still in `themes/makespace/archetypes/`, ready for when they come back;
the pages themselves are in git history (`git checkout <commit> -- content/studies content/equipment`).

`members` is a taxonomy (declared in `hugo.toml`), so each member gets a listing page at
`/members/<name>/`. It is the only taxonomy configured, though `page.html` and `makes/single.html`
also render a `tags` terms block that currently never has anything to show.

The `makes` archetype is a large aspirational template (equipment used, techniques, difficulty…)
that no existing page follows — real makes carry only `title`, `date`, `draft`, `members`,
`params.images` and a sentence of body text. Match the existing pages, not the archetype.

## Theme structure worth knowing

- `layouts/_partials/menu.html` does not use Hugo's menu system at all. The order is **Search**,
  **Makes**, **Photos**, **Writeups**, then **Post something** (the three submission forms), then
  **Other**, then **Resources** (the members' app and the Google Forms) — sorted by how often a
  group is wanted rather than by what kind of thing it holds, which is why Other sits below the
  forms instead of alongside the sections it is one of. Search is a bare link rather than a group,
  since there is nothing under it, and it is first because it is what someone who does not already
  know where a thing lives reaches for. The three sections come from a hardcoded list;
  Other is a second, separate call, so adding a section means adding it to the list *and*
  giving it an `_index.md`. A section with no `_index.md` does not exist as far as Hugo is
  concerned, so it is skipped rather than rendering a heading that links nowhere.
- A section group is `layouts/_partials/nav-section.html` — its own partial only because the groups
  are no longer in one run, and a second copy of that markup would be a second place to get the
  current-page marker wrong. **A group is an `<h2>` and a `<ul>`, not a disclosure**: with four
  pages listed none is long enough for hiding it to be worth a click, so the indent on the list is
  all that says which heading the pages belong to. They were `<details open>` — that, and the
  `navCollapsed` front-matter field that closed Other's, are gone. A section with nothing in it yet
  renders its heading and no list at all, which is why groups are spaced by a margin above the
  heading rather than below the list.

  **A group lists four pages and then "More (N)", linking to the section.** The sidebar is a way
  in, not a table of contents, and a section that grows should not grow the navigation with it. N
  counts what is *not* shown — 34 pages in Other reads "More (30)" — because a number beside a link
  that offers more is the number it will show you, and a total there would contradict the four
  names above it. The one page listed whatever its position is the one being read: it is appended
  when the cut would have dropped it, so the current-page mark still appears in the group it
  belongs to. Both bare-text groups sit inside the limit already, so neither is truncated — but
  they do their own listing, and a fifth resource link would need this doing again in
  `menu.html`.
- "Post something" has a plain-text heading because no section page sits behind it; "Resources"
  links to a `resources` section that does not exist, so its `href` renders empty — `site.GetPage`
  returns nil there and Hugo tolerates it silently.
- **Below the breakpoint the whole sidebar folds into one more disclosure, "Menu", closed.** The
  navigation stacks above the page on a narrow window, where open it is a screenful of links between
  the masthead and the first word of the text. The markup says closed, because a phone is the case
  that needs it and CSS cannot set an attribute; above the breakpoint `main.css` hides the summary
  and forces the contents back open with **`content-visibility: visible` on `::details-content`** —
  the only part of a closed `details` an author stylesheet can reach.

  That rule is wrapped in `@supports selector(::details-content)`, and the guard is the safety of it
  rather than politeness: where the pseudo-element is not understood the contents cannot be
  revealed, so the summary has to stay and a wide window gets the same "Menu" bar a phone does.
  Hiding the summary unconditionally is the version that loses the sidebar entirely on an older
  browser.

  The bar undoes two things ds does to every `summary`: `width: fit-content`, which for a bordered
  bar means a box the width of the word rather than of the page, and the arrow — an absolutely
  positioned `::before` at `left: 0`, which is hard against the border here, so it is moved in by
  the same padding as the text. Keeping that arrow is the point, since it is the only thing saying
  whether the menu is open or shut.
- **`--sidebar` is a fixed 18rem, not `auto`.** An auto track is sized by whatever the longest link
  in it happens to be, so the navigation column — and with it the left edge of the text beside it —
  moved from page to page as groups opened, closed and changed contents. 18rem is set from the
  longest thing in the list, "Report an incident or injury [ext]" at 264px, which is what makes it
  the one number that decides the width. **`--width` carries the same 3rem**, so widening the nav
  came out of the page's margins rather than out of the column beside it: the text column is the
  same 832px it was at a 1512px window, and the band, the text and the footer still share their
  edges because all three are the same `.width`. The two move together or the column beside the nav
  pays for it. Below the breakpoint `--sidebar` is unused, since the nav stacks above the page.
- **The search link is sized explicitly** (`.nav-search`), because it is the only item in the
  navigation that is not inside a `details`: `ds.elements.css` sizes `details` at 19px and
  everything in a group inherits that, while a bare `<a>` inherits the body's 16px. Left alone the
  first link in the sidebar is the one that is a size smaller than the rest.
- **The footer is a four-column grid** (`_partials/footer.html`): the page's provenance, the
  Resources links, where Makespace is and how to reach it, with the logo in the top right and the
  licence note across the foot. The logo stands where the words "Makespace." used to, and is
  deliberately *not* a link — the masthead logo already goes home, and two links to the same place
  put two identical entries in a screen reader's links list. It sits in the markup after the columns
  of words, where a reader meets it, and is *placed* into the corner by the grid rather than flowed
  there, so the visual order costs nothing in reading order.

  **All four columns carry an `h2`**, the provenance one reading "Page info", and inside it the edit
  link leads rather than trails: it is the only thing in the column a reader can act on, and at the
  foot it sat below a commit subject of unpredictable length, so where it landed depended on somebody
  else's prose. The heading rule they share is what keeps them one size — and note the sidebar's
  rules say `.columns > nav`, not `nav`, because the Resources block is a `nav` too. Unqualified they
  reached it and sized that one heading at 19px against the footer's 0.9rem; its own class rules put
  back the margins and the list styling, so nothing but the size gave it away.

  The tracks are named explicitly, `repeat(3, minmax(min-content, max-content))` plus a flexible
  fourth. That is deliberate, and the two grids it is not are both failures this has already had.
  It was `repeat(auto-fit, minmax(12rem, max-content))` and the fifth column wrapped under a hand's
  depth of blank space; tune the minimum down and `management@makespace.org`, one unbreakable
  257px word, overflows instead. No value works, because an auto-repeat track may not be sized
  intrinsically — a rule of the grid spec that applies *only* to auto-repeat, which is why naming
  the tracks steps around it. Then it was flex, which sizes from content but cannot put a thing in
  a corner. **The fourth track's minimum is `min-content`, not the `0` a bare `1fr` implies**, and
  that floor is load-bearing: left flexible from zero the logo measures 0×0 at the 769px
  breakpoint — not clipped, not wrapped, silently absent — because the three columns of words take
  the row. For the floor to hold, `.footer-logo img` must also opt out of the site-wide
  `img { max-width: 100% }`: a percentage max-width makes an image's min-content contribution zero
  (it can always scale down, so it always fits), which hands the track a floor of nothing. Both
  halves are needed; removing either brings the vanishing logo back.

  **The whole footer is one size, `0.9rem`, set once on `.footer-columns`**, with headings differing
  from the words beneath them by weight alone — which is what `Published` and its date already did,
  and now what the rest matches. It is smaller than the page's own text on purpose: the footer is
  furniture and should read as quieter. Inheriting that size is not enough on its own, because the
  ds element layer gives `p` and `ul` sizes of their own (1rem, and 1.1875rem from the desktop
  breakpoint) and an element told what size to be does not inherit one — so `.footer-columns
  :where(p, ul, ol)` sets those back to `inherit`. Those two tags are the only ones ds sizes in
  here; the links, list items and spans were all 19px purely by inheriting from them.
- **The repository is licensed twice** — `LICENSE.md` at the root, with the full texts under
  `LICENSES/`. Code is Apache-2.0, content CC BY-NC-SA 4.0, and three things are carved out: the
  logo and trademarks (reserved, and licensed in the branding repo), the three `ds.*.css` files
  (MIT, Crown Copyright, from govuk-frontend), and any page carrying its own `params.license`.
  The footer says the same in a sentence, so the answer is on the page and the file is for the
  exceptions — which means **the "except where noted" clause is load-bearing**: a member's page
  prints its own licence through `license.html`, and without that clause the footer would contradict
  it. Both licence texts are committed rather than linked, because Apache §4 and the MIT notice each
  require the terms to travel with what they cover.
- **The repository URL is `params.repoURL`**, read by `pageinfo.html` for the commit and edit links
  and by the footer for the licence note. It was a literal in `pageinfo.html` when it had one user;
  a second copy is how two URLs drift apart with neither looking wrong.
- **Contact details come from `data/contact.toml`**, sourced from
  <https://web.makespace.org/contact-us/>, which is the page members are pointed at and therefore
  the one to trust if the two disagree. Two things about the markup are load-bearing. The block is
  an `<address>` element, which is specifically for the contact details of a document or its nearest
  article — not a general-purpose element for postal addresses — and browsers italicise it by
  default, which `main.css` undoes. And the telephone link **needs `| safeURL`**: Go's html/template
  trusts only http, https and mailto in an `href` and silently rewrites anything else to
  `#ZgotmplZ`, so a `tel:` link is dead without it. At 320px `management@makespace.org` is 200px of
  the 265px column — the tightest thing in the footer, and a longer address would overflow it. It
  was 257px before the footer went down to `0.9rem`, so the margin is more comfortable than it was,
  but it is still the number that decides how narrow the footer can be.
- **Resources appear twice, in the sidebar and in the footer**, so they are reachable from the
  bottom of a long page without scrolling back up. Both read `data/resources.toml`; add a link
  there rather than to either template, because a URL written out twice eventually differs in the
  two places and neither copy looks wrong. Pages in a `content/resources/` section, should one ever
  exist, are rendered after the data links by both, with no entry needed. Note the data file is read
  through **`hugo.Data`**, not `site.Data`, which is deprecated as of Hugo 0.156 and warns on build.
- The logo is **not** in this repository. `_partials/header.html` fetches it from
  `github.com/Makespace/Branding` (`params.logoURL`, a raw.githubusercontent.com URL on `master`)
  so there is one canonical copy. Unlike a photo, a logo that cannot be fetched fails the build.
  It is 2000×1413 — *not* square, unlike the `static/logo.webp` it replaced — so the `width` and
  `height` attributes are computed from the resized resource; hardcoding a square squashes it. Note
  Hugo's `getresource` cache never expires, so a change in the branding repo is only picked up once
  that cache is dropped; `static/logo.webp` is now unreferenced but still published at `/logo.webp`.
- **Each section links to the form that adds to it.** `content/<section>/_index.md` carries
  `params.submitPage`, and `section.html` renders it as a link — `/photos/` offers "Add photos",
  `/makes/` offers "Add a make". The mapping lives with the content rather than in a table in the
  template, and the link's wording is the form page's own title, so it cannot drift from what the
  nav calls it.
- **Every page carries its provenance**, from `_partials/pageinfo.html` in `baseof.html`: publication
  date, last edited date, the subject and short hash of the last commit that touched it, and an
  "Edit this page" link to GitHub. It renders in the site's `<footer>`, above "Makespace.", rather
  than at the end of `<main>` — which is why its wrapper is a `<div>` and not a `<footer>`, an
  element HTML does not allow inside another one. All of it comes from `enableGitInfo`, which has three
  consequences worth knowing. The build needs `.git`, so `.dockerignore` no longer excludes it and
  the `Dockerfile` copies it (plus `git config --global --add safe.directory`, since the repository
  is owned by another user inside the image). CI needs `fetch-depth: 0`, because a shallow clone has
  no per-file history and the footer would silently come out blank. And `[frontmatter] lastmod`
  must list `:git`, or `.Lastmod` falls back to `.Date` and "last edited" can never differ from
  publication. Pages with no file (taxonomy terms) and pages not yet committed render nothing rather
  than an invented date. Note the whole build **fails** outside a git repository — `failed to load
  Git data: fatal: not a git repository` — so the site cannot be built from a tarball while this is
  on.
- All internal links use `RelPermalink`, never `Permalink`, so they follow whatever origin the site
  is served from — `hugo server`, the Fly machine, or the domain when it moves.
- `layouts/_markup/render-link.html` adds `rel="external"` to any absolute link in markdown.
- Elements needing JavaScript get `class="needs-js"`; `_partials/head.html` hides them via a
  `<noscript>` style block. The only current user is the Web Share button in
  `_partials/share-button.html`.
- **CSS is five files under `themes/makespace/assets/css/`**, `@import`ed by `main.css` in this
  order and bundled into one stylesheet by **`css.Build`** in `_partials/head/css.html`:

  | File | Edit it? | What it is |
  |---|---|---|
  | `ds.tokens.css` | **no** | the ds token layer, a byte-for-byte copy |
  | `site.tokens.css` | yes | **every Makespace value**, written back into ds at the bottom |
  | `ds.elements.css` | **no** | ds's defaults for bare HTML, a byte-for-byte copy |
  | `ds.body.css` | **no** | the ds components, a byte-for-byte copy |
  | `main.css` | yes | the site's own rules, last so it can override without specificity |

  **`ds.elements.css` must load before `ds.body.css`,** and the reason is not obvious: element
  selectors normally lose to class selectors, so the layers rarely compete — but every link-bearing
  component (`ds-button`, `ds-footer__link` and a dozen more) defines `:link`/`:visited`, which ties
  exactly with `a:link` from the element layer. Ties break on source order, so the wrong way round
  `<a class="ds-button">` comes out link-coloured. The two files play opposite roles: `ds.body.css`
  is entirely class-scoped and styles nothing until markup opts in, while `ds.elements.css` restyles
  bare HTML everywhere at once — which is how this site gets ds typography, links and form controls
  without a class on every element. Drop that one `@import` and the markup keeps working, unstyled.

  **Both `ds.*` files are pristine ports and neither is edited — the theming direction runs the
  other way.** `site.tokens.css` declares the site's own `--color-*` names and then assigns them
  onto the ds tokens (`--ds-brand-colour: var(--color-accent)`), which works because ds reads every
  colour through `var()` at runtime and this file loads after `ds.tokens.css`. The point is that
  regenerating ds is then a swap of the three `ds.*` files with nothing of ours to re-apply, and there is exactly
  one place a colour is decided. The trap is that a `--color-*` name must hold a literal: point one
  back at the ds token that already points at it and the pair is a reference cycle, which CSS
  resolves by discarding both, so text silently falls back to browser-default black.

  `ds.css` is a de-branded port of the GOV.UK Design System (`govuk-frontend` 6.4.0) with every
  class renamed `govuk-` → `ds-`; **the GDS docs are the reference manual**, substituting the
  prefix. Its own `USAGE.md` — in the source tree it came from, `~/scratch/2026-07-08-gds` — is the
  manual for using it, and §2 there is fourteen rules that are cheap to honour and expensive to
  discover later.

  The reason the tokens sit apart from the rules is that they are the part someone restyling the
  site is meant to touch, and they should not have to read past the layout to find them — so
  neither token file may contain a selector. Order is load-bearing in one direction: `ds.tokens.css`
  must precede `ds.body.css`, whose components read those variables.

  **`ds.body.css` is entirely class-scoped** — every selector contains a `.ds-` class — so it styles
  nothing until markup opts in. Adding it changed no existing page, and the migration to ds markup
  can proceed a template at a time.

  Bundling is the point of `css.Build`, not an optimisation: handed an unresolved `@import`, a
  browser makes a second, render-blocking request for the imported file. Development gets the bundle
  as-is; production is minified by the same esbuild pass and SRI-fingerprinted. Because esbuild
  minifies in place rather than renaming, the built file is `main.<hash>.css` and no longer carries
  `.min`. It is **127 KB** (16.6 KB gzipped, 13.5 KB brotli), and note the Go server does no
  compression at all today, so the uncompressed figure is what visitors actually download.

- **Makespace orange is `#f25826` and is not the brand colour in ds terms.** At 3.39:1 on white it
  can be neither text on the page nor a ground for white text, so it lives in the palette as
  `--ds-colour-makespace-orange` for decoration only, alongside `--ds-colour-makespace-green`
  (`#89c541`). Both are sampled from the logo artwork in `Makespace/Branding` rather than named from
  memory — they were `#ff6900` and `#93bc08` until the masthead band needed to match the drawing, and
  neither of those is in the logo. The masthead band is painted in them, so **these two values and
  the two fills in `static/img/bond.svg` are one decision written twice**: change one without the
  other and a seam appears across the masthead.
  `--color-accent` is `#c14a00`, a dark in the same hue family, and it is dark because
  ds's `--ds-brand-colour` — which it feeds — has to work in both directions: `ds-button--inverse`
  paints it as text on white, while the interruption panel, notification banner and inverse service
  navigation paint white text on it. Every value in `site.tokens.css` is contrast-checked with the
  ratio noted beside it; changing one means re-checking it.
- **Links are ds's blue and must never be orange.** They were `#a84300`, a shade darker than the
  accent — the relationship GDS encode — and it read as decoration rather than as something to
  click. So `site.tokens.css` overrides none of the link tokens and `main.css` carries no `a` colour
  rule: ds's own `#1a65a6`, `#54319f` visited and `#0f385c` hover stand. This is the one place the
  site does not take the accent, and matching links to the masthead is the change to refuse. It goes
  wider than anchors — `ds.elements.css` paints `<summary>` in `--ds-link-colour` too, so the
  navigation's group headings turned orange with them.
- **The page is three full-width bands, each wrapping its contents in a `.width` element**: the
  masthead (the logo, on the bond band), the page itself (navigation beside `main`), and the footer
  (provenance and site line, on a quiet grey under a rule in Makespace orange). That split is the
  whole trick —
  the band carries the colour edge to edge while the `.width` inside it holds a centred, capped
  column, so the logo, the first word of the text and the footer all share a left edge. `--width`
  sets how wide that column may get. **The masthead logo is the full-colour one, on a white corner
  the band fades out of** — the logo is orange and green on transparency with no white of its own,
  so it needs a light ground to be itself on, and the white end of the band is what gives it one.
  The two are one decision: the logo was flattened to a white silhouette (`filter: brightness(0)
  invert(1)`) for exactly as long as the band was orange under it, so painting the band orange
  again means bringing the filter back with it or the mark vanishes into its own ground.
- **The masthead band is `static/img/bond.svg`, a brick bond that walks into a honeycomb** — white
  fading into orange, the drawing, then flat green. Only the middle is a file: the ends are paint,
  so the band runs edge to edge at any width while the drawing is never repeated and never scaled.
  The join is silent because the drawing's own ends are already flat — its white mortar fades to
  nothing by x=0 and x=1600, no orange tile is drawn past x≈1172, and the last 24px are green tail.

  Five things about it are load-bearing.

  It is authored at 1:1 pixels with `preserveAspectRatio="none"`, so **its 80px height must be the
  band's height or the tiles squash.** 80px is what `padding-block` and the logo already come to,
  which is the only reason `background-size` may say `100%` rather than a number.

  **A percentage in `background-position` is not what it is anywhere else**: it offsets by
  (box − image) × the percentage, so `50%` centres the image rather than pushing it half the box
  across. The first attempt wrote the band's opening edge as a plain left offset and it landed at
  135px on every window, under the logo instead of past it. It is now written from the centre out,
  with `--band-width / 2` undoing the image half the percentage has already taken off, and the two
  arms of the `max()` meet exactly at a window of `--width`.

  **The ground under the drawing is a gradient, and only its two ends are ever seen.** The far end
  is a hard stop at 50% rather than a sized flat: the drawing is opaque and always covers the
  centre, so where orange meets green is never seen, and 50% keeps that end out of the arithmetic
  altogether.

  **The near end is the white the logo sits on, and it has to reach the orange exactly where the
  drawing begins** — finish late and the fade is painted over, leaving white that stops dead at the
  drawing's edge; finish early and the logo is on orange, which is what the white is there to
  prevent. So `--band-start` says where the drawing's left edge falls, and **that is a second
  spelling of what `background-position` says, not the same one**: a percentage in a gradient stop
  is a fraction of the box, while a percentage in `background-position` is a fraction of
  (box − image). The two have to be changed together. The gap between logo and drawing is
  `--space * 3` rather than the `1.5` it was for the same reason — it is now what the fade happens
  across, and a fade needs room to be a fade rather than an edge.

  And **`css.Build` needs `externals`** for the `url()` to survive: esbuild treats it like an
  `@import`, something to resolve on disk, and a site-absolute path is not on disk relative to the
  CSS — so the whole build fails with `Could not resolve "/img/bond.svg"` rather than the URL
  passing through.

  The drawing takes 1600px to complete, which is wider than the space it gets on a laptop: below
  about 1440px the right edge is a crop rather than the flat green tail. That is inherent to the run
  the SVG was exported at, and re-exporting a shorter one is the only way to change it.
- **The stylesheet is intentionally almost empty**, so that a member who wants to style the site
  properly has room to. It declares variables in `:root` — colours, font stack, `--space`,
  `--sidebar`, `--width` — and then only lays out what would be unusable without it: the bands and
  the two columns, the quilt,
  the photo grid on a make, the form. There is no decoration at all: no shadows, rounded corners,
  transitions, hover effects or font-size scale, and browser defaults are left to handle headings,
  code and blockquotes. When adding to it, prefer a new variable to a hardcoded value, and prefer
  restyling an element to inventing a class — the templates use eleven classes in total. Three
  traps: the two-column breakpoint is repeated as a literal in the `@media` query because CSS cannot
  use a variable there, so it has to be changed in both places; the markup carries no
  `.share-button` class, so the rules that used to style it never applied to anything; and the two
  columns need `min-width: 0`, since a grid item will not shrink below its content and one wide
  child — the form, a photo grid — would otherwise widen the column past the window and set the
  whole page scrolling sideways.

`TODO.md` tracks the outstanding work on the site.
