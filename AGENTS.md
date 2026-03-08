# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal Jekyll / GitHub Pages static site with three content files: `_config.yml`, `index.html`, and `index.md`.

### Running locally

- Start the dev server: `bundle exec jekyll serve --host 0.0.0.0 --port 4000`
- The site is served at `http://localhost:4000`.
- `index.html` (static HTML) takes precedence over `index.md` at the root URL.
- `index.md` has no YAML front matter, so Jekyll copies it as-is rather than rendering it through the Slate theme. This is by design for this repo.

### Notes

- Ruby and Jekyll/Bundler must be installed system-wide (`sudo apt-get install -y ruby-full build-essential zlib1g-dev && sudo gem install jekyll bundler`).
- Sass `@import` deprecation warnings during build are expected and harmless (from the `jekyll-theme-slate` gem).
- There are no tests, linter configs, or build steps in this repo. The only verification is confirming the site serves correctly.
