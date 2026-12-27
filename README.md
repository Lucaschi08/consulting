# website

Lucas Chi's US college admissions guidance site, served by GitHub Pages.

## Editing text (no code)

1. Go to https://app.pagescms.org and sign in with GitHub.
2. Open **Lucaschi08/consulting**.
3. Pick **English page**, **中文 page**, **About page (English)**, **About page (中文)**, or **Contact & photo (both languages)** in the sidebar.
4. Change any field and click **Save**. The live site updates in about a minute.

## Where things live

- `_data/en.yml`, `_data/zh.yml` — all page text (edited through Pages CMS)
- `_data/about_en.yml`, `_data/about_zh.yml` — About page text
- `_data/shared.yml` — email, booking link, LINE ID, headshot
- `_layouts/home.html`, `_layouts/about.html` — the design (only edit to change the look)
- `_includes/` — parts shared by every page: settings, menu, footer
- `index.html`, `zh/index.html`, `about/index.html`, `zh/about/index.html` — tiny stubs that pick the page and language
- `.pages.yml` — defines the Pages CMS editing forms
- `_config.yml` — `site_address` must match the public address (update it when a domain is connected)
- `preview-en.jpg`, `preview-zh.jpg` — picture shown when a link is shared in LINE, Facebook, etc.
- `sitemap.xml` — page list for Google
- `images/` — photos uploaded through Pages CMS
