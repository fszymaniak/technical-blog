# Technical blog
Technical Blog mostly about software testing in the .NET.

# Suggestions
If you have any ideas on what can I improve, do not hesitate to leave a comment on the [Issues tab](https://github.com/fszymaniak/technical-blog/issues).

# Stack
- GitHub Pages, built by [GitHub Actions](.github/workflows/pages-deploy.yml)
- Jekyll with the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme

# Running locally
Ruby 3.4 and Bundler are needed.

```bash
bundle install
bundle exec jekyll serve
```

The blog opens at http://127.0.0.1:4000/blog/. `root/index.html` is the page served at `softmaniak.com/`, and it redirects to the blog.

# Writing a post
Add `_posts/YYYY-MM-DD-title.md`. It will be published under `softmaniak.com/blog/posts/title/`.

```yaml
---
title: "Title of the post"
description: "One sentence for the home page and for shared links."
date: 2027-01-01 08:00:00 +0000
categories: [Testing]
tags: [api, dotnet]
image:
  path: /assets/img/covers/title.png
# Only for a post that belongs to a series:
series: "Name of the series"
series_title: "Short name of this part"
---
```

- **Cover:** open [tools/cover.html](tools/cover.html) in a browser, type the title and download the PNG to `assets/img/covers/`. A post without a cover uses `default.png` when its link is shared.
- **Series:** posts with the same `series` get a list of parts and links to the previous and next part, ordered by date.
- **Polish version:** save the translation in `_pl/` under the same file name as the English post. Both pages get a PL/EN switch. The Polish page is published under `softmaniak.com/blog/pl/title/` and is reached through the switch. It is not on the home page, in the search or in the RSS feed. Leave out `categories` and `tags` there.
- **Mermaid diagrams:** add `mermaid: true` to the front matter.
- **Accent colour:** change it in `assets/css/jekyll-theme-chirpy.scss` and `tools/cover.html`. The logo is `assets/img/logo.svg`, with copies in `assets/img/favicons/`.

# Comments
Comments use [giscus](https://giscus.app) and are off until these steps are done:

1. Turn on Discussions in the repository settings.
2. Install the [giscus app](https://github.com/apps/giscus) for this repository.
3. Get the category ID from [giscus.app](https://giscus.app) and fill in `category` and `category_id` in `_config.yml`.
4. Set `comments.provider` to `giscus`.

# Updating the theme
`_layouts/post.html` is a copy of the theme's file with added lines for series and the PL/EN switch. After a theme update, compare it with the new version.

# License
Copyright ©2023 Filip Szymaniak. Unless otherwise noted, all blog posts, photos, graphics, presentations and other media are published under Creative Commons Attribution 4.0 International.
