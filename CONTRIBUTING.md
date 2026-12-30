# Contributing a post

All the rules for a post, in one place. For the big picture, start with the [README](README.md). For a walkthrough, read the example for [Perconians](posts/2026/how-a-perconian-publishes/index.md) or for [community authors](posts/2026/community-post-from-a-fork/index.md).

## Before you start

- **Perconians** create a branch in this repository. If you cannot push, ask the blog team to add you to the Perconians group.
- **Community authors** fork the repository and work in the fork. The [community example](posts/2026/community-post-from-a-fork/index.md) explains forking, SSH keys, and pushing step by step.

Name the branch `blog/<post-id>`, for example `blog/replication-lag-pt-heartbeat`. A fix to a published post goes on `fix/<post-id>`.

## Files

```text
posts/2026/replication-lag-pt-heartbeat/
  index.md          the post
  cover.png         the cover, 1200×630
  lag-chart.png     pictures from the text
authors/mateo-alvarez/
  index.md          the author page, only with your first post
  avatar.png        a square portrait
```

- The folder name is the post id: a short version of the title, three to six lowercase words with hyphens. No date in it.
- The easiest start is to copy the folder of the closest example post and replace the text, pictures, and fields. Do not copy older imported posts: many have a date in the folder name and a `slug`, which new posts do not need.

## Front matter

The top of `index.md`, between two `---` lines:

```yaml
---
title: "Measuring replication lag with pt-heartbeat"
id: replication-lag-pt-heartbeat
date: "2026-11-12T09:00:00-08:00"
draft: false
origin: percona
description: "One or two sentences. This is the summary on the blog."
authors:
  - daniil-bazhenov
categories:
  - MySQL
tags:
  - Replication
  - Percona Toolkit
images:
  - cover.png
---
```

| Field | Required | What to put there |
| --- | --- | --- |
| `title` | Yes | The title of the post. It becomes the heading of the page. |
| `id` | Yes | The folder name. Never change it after publication: a new `id` makes a new post. It is also the address: `percona.com/blog/<id>/`. |
| `date` | Yes | Any time near today. It is only for the preview. The real date is set when the post is published. |
| `keep_date` | No | `true` only for an older post moved here from another blog. It is published with the `date` above instead of today's. |
| `draft` | Yes | `false` to publish. `true` keeps the post off the blog. |
| `origin` | Yes | `percona` for Perconians, `community` for community authors. It is only checked here: every post from git is published on the blog as a community post. |
| `description` | No | One or two sentences for the post list. Without it, the first paragraph is used. |
| `authors` | Yes | Author ids from `authors/`, not display names. A `percona` post lists only `staff` authors. |
| `categories` | Yes | One to three names from the list below. |
| `tags` | No | Two to five tags from the list. See below. |
| `images` | Yes | The cover first. It becomes the featured image, which is also the thumbnail in the blog list. If you have no cover, leave `images` out: the first picture in the text becomes the featured image instead. |

To take a published post down, set `draft: true` and keep the file. Deleting the file leaves the post on the blog.

## Categories

Use one to three of these names, copied exactly. They are the categories that exist on percona.com/blog. Any other name fails the check on your pull request, and the blog team is notified.

| Group | Categories |
| --- | --- |
| Databases and tools | MySQL, MariaDB, PostgreSQL, MongoDB, Valkey, ProxySQL |
| Percona | Percona Software, Percona Services, Percona Platform, Percona Announcements, Percona Events, Percona Live, Webinars |
| Topics | Benchmarks, Cloud, Database Trends, Hardware and Storage, Insight for DBAs, Insight for Developers, Monitoring, Open Source, Security, Storage Engine |

Start with the database. Add a Percona category or a topic only if the post is about it.

If nothing fits, do not invent a name. Ask in the pull request. The blog team creates the category in WordPress and adds it to the list; then your check passes. The list the check uses is [`tools/data/wp-categories.txt`](https://github.com/fhanapercona/percona-test-blog-repo/blob/tools/tools/data/wp-categories.txt) on the `tools` branch.

## Tags

- Two to five tags.
- Pick them from [`wp-tags.txt`](https://github.com/fhanapercona/percona-test-blog-repo/blob/tools/tools/data/wp-tags.txt), the popular tags that already exist on percona.com/blog. Upper and lower case do not matter.
- A tag that is not on the list is left out when the post is published. The check names it, but does not fail.
- Name the tool or feature: `InnoDB`, `Replication`, `Percona Toolkit`.
- If a tag is missing and more posts will use it, ask in the pull request. The blog team creates it in WordPress and adds it to the list.
- Do not repeat the category, your name, or the word Percona alone.

## Text

- Do not start with `# Title`. The title comes from `title`. Sections start at `##`.
- Name the language of code blocks: ```` ```sql ````, ```` ```bash ````.
- A diagram can be a [Mermaid](https://mermaid.js.org/intro/syntax-reference.html) block instead of a screenshot. The preview draws it.
- The [Perconian example](posts/2026/how-a-perconian-publishes/index.md) ends with every formatting element a post can use.

## Images

- Put pictures next to `index.md` and link them by filename: `![What the picture shows](lag-chart.png)`.
- The cover is 1200×630, the size used when the post is shared.
- The text column is 855px wide, so about 1600px wide is enough. Use JPEG or WebP for photos, PNG or WebP for screenshots.
- Keep each file around 200–400 KB. A file of 3–4 MB is too heavy.

## Author page

With your first post, add `authors/<name-surname>/index.md`:

```yaml
---
id: mateo-alvarez
name: "Mateo Alvarez"
type: community
role: "Database engineer"
company: "Fieldnote Analytics"
github: "https://github.com/..."
linkedin: "https://www.linkedin.com/in/..."
image: avatar.png
---

A few sentences about you. This is the bio under your posts.
```

The id is lowercase with hyphens: `name-surname`. Not `name_surname`, not `name.surname`, no capitals. `type` is `staff` for Perconians and `community` for everyone else; it is only checked here and does not change how your posts appear. The portrait is a square of about 400px next to `index.md`.

What reaches your WordPress profile:

| From the author page | WordPress profile |
| --- | --- |
| `name` | Display name, first and last name |
| The text below the front matter | Bio and Long Bio |
| `github`, or `linkedin` if there is no GitHub | Website link |
| `image` | Profile photo |
| Every post from git | The Percona Community shield, whatever `type` or `origin` says |

- **Community authors** get a new WordPress profile with the first post. Later changes to the author page update it.
- **Perconians** get the same git profile as everyone else. Only the blog team can link an author id to an existing WordPress account; a linked account is never overwritten, only its empty fields are filled.
- Your author id must not belong to an existing WordPress account (for example an employee's). If it does, the post is not published: pick another id, or ask the blog team.
- `role`, `company` and a second link are kept in git only.

## Check and preview

The pull request does both for you: the first comment links to a preview, and the Feed check turns red if a file is wrong.

To check on your computer, install [Hugo](https://gohugo.io/) 0.168 or newer and Python 3, then get the tooling from the `tools` branch:

```bash
git fetch https://github.com/fhanapercona/percona-test-blog-repo.git tools
git archive FETCH_HEAD tools | tar -x   # puts the tooling in tools/ (git ignores it here)
make -C tools serve    # preview at http://localhost:1314/ , drafts included
make -C tools check    # the same check the pull request runs
```

The check catches a missing author page, a malformed author id, a category that is not on the list, and a picture the text names but that is not next to the post. It does not read the writing.

## Review

- Review by people who know the subject. Ask them, or wait for the blog team to find reviewers. The blog team merges.
- Fix comments by pushing to the same branch. The preview updates.
- No reviewers, or declined: close the pull request and try another post.

## After publication

- The first few days: change the post in a new pull request on `fix/<post-id>`.
- After that, the blog team may polish the post in WordPress. From the first edit in WordPress, the repository stops updating that post. [Open an issue](https://github.com/fhanapercona/percona-test-blog-repo/issues/new) with a link to the post and what should change.
