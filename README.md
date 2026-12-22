# speric.github.com

Source repository for [ericfarkas.com](https://ericfarkas.com) — a personal site and blog built with [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://pages.github.com/).

## Repository Overview

- `_config.yml` — Jekyll configuration (`kramdown`, `rouge` syntax highlighting, `/posts/:title` permalinks).
- `_layouts/` — Shared page layouts (`layout.html` site shell and `post.html` article template).
- `_posts/` — Published blog posts (`YYYY-MM-DD-slug.markdown` / `.md`).
- `archives/` — Archived posts kept out of `_posts/`.
- `_data/books.yml` — Reading list grouped by year, driving the visual cover grid on `/books`.
- `books/` — Books page (`books/index.html`) and individual book highlight/quote pages.
- `assets/` — Stylesheets (`assets/css/style.css`, Bootstrap, syntax themes, social webfonts) and images (`assets/images/`, including `headers/` and `books/` cover thumbnails).
- Top-level pages — `index.html` (post index), `about.html`, `quotes.html`, `ruby.html`, and `atom.xml` (feed).
- `CNAME` — Custom domain configuration (`ericfarkas.com`).

## Running Locally

### Prerequisites

- **Ruby 3.2+** (avoid the older macOS system Ruby; install via [Homebrew](https://brew.sh/), [rbenv](https://github.com/rbenv/rbenv), or [mise](https://mise.jdx.dev/))
- **Bundler** (`Gemfile.lock` is bundled with Bundler 4.x)

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/speric/speric.github.com.git
   cd speric.github.com
   ```

2. Ensure Bundler is installed for your active Ruby:

   ```bash
   gem install bundler
   ```

3. Install the site dependencies (`github-pages`, `jekyll`, `kramdown`, `webrick`):

   ```bash
   bundle install
   ```

4. Start the local Jekyll server:

   ```bash
   bundle exec jekyll serve --livereload
   ```

5. Open [http://localhost:4000](http://localhost:4000) in your browser.

To build the static site into `_site/` without starting the server:

```bash
bundle exec jekyll build
```

## Common Updates

- **Add a blog post:** Create `_posts/YYYY-MM-DD-your-title.md` with `layout: post` front matter.
- **Add a book:** Add the cover image to `assets/images/books/` and append an entry (`title`, `author`, `url`, `cover`) under the appropriate year in `_data/books.yml`.

## Deployment

Pushing commits to `master` triggers an automatic GitHub Pages build and deploys to [ericfarkas.com](https://ericfarkas.com).
