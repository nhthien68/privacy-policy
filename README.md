# Privacy Policy Website

This repository hosts a lightweight GitHub Pages website for multiple app privacy policies.

## Local Development

Serve this folder at `/privacy-policy/` with a local static file server. The
homepage uses root-relative `/privacy-policy/` asset and policy links to work
at both production homepage URLs; opening the HTML directly as a file does
not resolve those links.

## GitHub Pages Deployment

1. Push the repository to GitHub.
2. Open repository `Settings`.
3. Go to `Pages`.
4. Under `Build and deployment`, choose `Deploy from a branch`.
5. Select:
	- Branch: `main`
	- Folder: `/(root)`
6. Save the settings.

The official homepage is `https://canlua.io.vn/`. This project is currently
served at `https://canlua.io.vn/privacy-policy/`; its GitHub Pages URL redirects
to that project path. Both homepage URLs currently serve a page, so the HTML
declares `https://canlua.io.vn/` as canonical.

When releasing homepage changes, update the root homepage deployment as well
as this project. Publishing this repository alone does not verify that the
root homepage has received the changes. Homepage asset and policy links use
`/privacy-policy/` paths so the same HTML works at either location.

## URLs

- Homepage: `https://canlua.io.vn/`
- Quay So: `https://canlua.io.vn/privacy-policy/app-quay-so/`
- CanLua68 privacy policy: `https://canlua.io.vn/privacy-policy/app-can-lua/`
- Battery Alert: `https://canlua.io.vn/privacy-policy/app-battery-alert/`
- Quản lý nhà trọ 68 (Motel): `https://canlua.io.vn/privacy-policy/app-motel/`
- Sổ Đi Đám: `https://canlua.io.vn/privacy-policy/app-so-di-dam/`

## Adding New Apps

Create a new folder like `/new-app-name/index.html` and link it from the homepage.

## SEO and indexing

The CanLua68 homepage includes Vietnamese search metadata, a canonical URL,
Open Graph and Twitter preview metadata, and JSON-LD describing the page and
Android application. Its visible logos use the existing 120px asset; the full
1024px icon is retained for social previews.

After deploying to GitHub Pages:

1. Confirm `https://canlua.io.vn/privacy-policy/sitemap.xml` is accessible.
2. Submit that sitemap in Google Search Console for the verified
   `canlua.io.vn` domain property or the `https://canlua.io.vn/` URL-prefix
   property. The sitemap includes the root homepage, outside its own directory,
   so submit it through a property that covers the root URL.
3. Use URL Inspection for `https://canlua.io.vn/` to check the indexed canonical
   and optionally request a recrawl after updating an already indexed page.
4. Check structured data with Schema.org Validator. Google software-app rich
   results additionally require verified offer and review/rating data; the page
   does not invent these values or guarantee a rich result.

Keep `sitemap.xml` updated when adding or removing public pages. It includes
only public HTML pages, excluding the Search Console verification file.

GitHub Pages hosts this project under `/privacy-policy/`. Crawlers read
`robots.txt` at `https://canlua.io.vn/robots.txt`, so adding one inside this
project would not control crawling. If a domain-level file is added, ensure it
allows both the root homepage and `/privacy-policy/`; optionally add:

```text
Sitemap: https://canlua.io.vn/privacy-policy/sitemap.xml
```

References: [Google title links](https://developers.google.com/search/docs/appearance/title-link),
[sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap),
[software-app structured data](https://developers.google.com/search/docs/appearance/structured-data/software-app),
and [robots.txt placement](https://developers.google.com/crawling/docs/robots-txt/create-robots-txt).
