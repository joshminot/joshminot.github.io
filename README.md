# Personal site
## [joshminot.github.io](https://joshminot.github.io/)

Source for the site above — a GitHub Pages site built with Jekyll using the
`jekyll-theme-minimal` theme.

## Layout

- `_config.yml` — site title, description, logo, Twitter handle, and theme
- `_layouts/default.html` — customized copy of the theme's default layout
- `index.md` — home page (about, publications, blog post links)
- `contact.md` — contact page
- `blog/post_N/` — one folder per blog post: `post_N.md` plus its images
- `assets/img/` — shared images (incl. the header logo set in `_config.yml`)

## Adding a blog post

1. Create `blog/post_N/post_N.md` (start with the same Home | Contact nav line
   used in existing posts) and put its images in the same folder.
2. Link it from the "Blog posts" list in `index.md`.

## Local preview (optional)

GitHub Pages builds the site automatically on push to `master`. To preview
locally, install the `github-pages` gem and run:

```sh
bundle exec jekyll serve
```
