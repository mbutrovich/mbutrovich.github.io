# mattbutrovi.ch

Source for [mattbutrovi.ch](https://mattbutrovi.ch), built from a January 2025 snapshot of the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (commit [`caf9976`](https://github.com/alshedivat/al-folio/commit/caf9976175684ff8c9df6859ea192350df1e9ce1)). The theme's demo content and tooling have been removed. Its layouts, includes, plugins, and styles remain, so features such as blog posts still work.

## Updating the site

Edit `_pages/about.md`, `_bibliography/papers.bib`, or files under `assets/`, then push to `main`. The `Deploy site` workflow builds the site and pushes it to the `gh-pages` branch, which GitHub Pages serves.

## Adding blog posts

1. Remove `_pages/blog.md` and `_posts/` from `exclude` in `_config.yml`.
2. Set `blog_name` and `blog_description` in `_config.yml`.
3. Add posts as `_posts/YYYY-MM-DD-title.md` with `layout: post`, `title`, and `date` in the front matter. They are served at `/blog/:year/:title/`.

The al-folio repository at commit `caf9976` has an example post for each feature (math, code, charts, and so on) in its `_posts/` directory.
