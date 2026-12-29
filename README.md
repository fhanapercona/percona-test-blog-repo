# Blog tooling

The build, check and publishing logic for the blog. Posts and author pages live on `main`; the workflows there check out this branch into `tools/` before they build.

| Path | What it does |
| --- | --- |
| `tools/hugo.yaml`, `tools/layouts/` | Hugo config and templates: turn the Markdown posts into HTML, and build the author preview site |
| `tools/scripts/check-feed.py` | Checks every post: ids, required fields, authors, categories, images |
| `tools/scripts/wp-api-publish.py` | Sends changed posts to WordPress through the REST API: posts, images, tags, authors |
| `tools/scripts/render-build.sh` | Build command for the Render preview of each pull request |
| `tools/data/wp-categories.txt` | Categories that exist in WordPress |
| `tools/archetypes/` | Starter files for a new post or author page |
| `tools/Makefile` | `make -C tools check`, `make -C tools serve`, `make -C tools preview` |

Changes to this branch go through a pull request.
