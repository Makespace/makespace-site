Two licences apply to this repository, one to the code and one to the content, except where something is separately licensed.

**The code** — the Go server, the Hugo templates, the stylesheets and scripts under `themes/makespace/`, and the build and deployment configuration — is licensed under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0). The full text is in [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt).

**The content** — everything under `content/` and `data/`, and the prose in this repository's documentation — is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

Separately licensed, and not covered by either of the above:

- **The Makespace logo, associated trademarks, and branding elements are reserved and may not be used without permission.** That includes `static/logo.webp` and the logo the site fetches at build time. They live in [Makespace/Branding](https://github.com/Makespace/Branding) and are licensed there.
- `themes/makespace/assets/css/ds.tokens.css`, `ds.elements.css` and `ds.body.css` are derived from [govuk-frontend](https://github.com/alphagov/govuk-frontend) 6.4.0, which is MIT licensed and Crown Copyright (Government Digital Service). The notice is in [`LICENSES/MIT-govuk-frontend.txt`](LICENSES/MIT-govuk-frontend.txt).
- Pages contributed by members carry their own licence in their front matter — `params.license`, an [SPDX identifier](https://spdx.org/licenses/), rendered at the foot of the page. That licence covers the words and photos on the page, and applies to it in place of the content licence above.
- Photos are served from object storage rather than committed here; a page's own licence covers the photos on it.
