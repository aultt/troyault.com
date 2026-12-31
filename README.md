# troyault.com

Troy Ault's profile site: a single Jekyll page, published by GitHub Pages from `main`.

## Update the content

Edit `_data/profile.yml`. Jobs, results, projects, posts and links all come from that file.
Keep titles, dates and results in step with [LinkedIn](https://www.linkedin.com/in/troyault).

| File | Purpose |
|---|---|
| `_data/profile.yml` | All content |
| `_includes/profile.html` | Page structure |
| `_layouts/site.html` | Document head, social and search metadata |
| `assets/css/site.css` | Styles, including print |
| `assets/img/` | Portrait and favicon |

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. To make a PDF, print the page from the browser.

## Previous theme

The old Orbit theme files (`assets/plugins`, `assets/images`, `assets/js`, `_sass`, `_data/data.yml`
and the older includes and layouts) are still in the repository but are no longer used or published.
