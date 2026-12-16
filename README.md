# the-jdeland.github.io

Personal website of Joshua DeLand, built with Jekyll. GitHub Pages builds it for you
automatically, so you never need to install anything.

## Put it online (one time)

1. Sign in to GitHub as **The-jdeland**.
2. Create a new **public** repository named exactly `The-jdeland.github.io`.
3. On the new repo page, click **uploading an existing file**, drag in *everything inside*
   this folder (including the `_layouts`, `_data` and `assets` folders), and click **Commit changes**.
4. Go to **Settings → Pages** and check that *Source* is **Deploy from a branch**, branch
   `main`, folder `/ (root)`.
5. After a minute or two the site is live at <https://the-jdeland.github.io>.
   (The **Actions** tab shows build progress and any errors.)

## Editing

You can edit any file right on github.com: open it, click the pencil icon, make your change,
and click **Commit changes**. The site rebuilds in about a minute.

| To change...                       | Edit this file          |
|-----------------------------------|-------------------------|
| Homepage text, news               | `index.md`              |
| Research projects and talks       | `research.md`           |
| Bio / personal life               | `bio.md`                |
| **Reading list**                  | `_data/reading.yml`     |
| Name, email, LinkedIn, CV link    | `_config.yml`           |
| Menu tabs                         | `nav:` in `_config.yml` |
| Colors and fonts                  | top of `assets/css/style.css` |

### Adding a book or paper
Open `_data/reading.yml` and copy an existing entry:

```yaml
- title: Chaos and Nonlinear Dynamics
  authors: R. C. Hilborn
  kind: book            # book | paper | article | other
  area: academic        # academic | non-academic
  status: reading       # reading | up-next | finished
  link: https://...     # optional
  note: Optional comment.
```

When you finish something, change `status: reading` to `status: finished`.
If an entry won't save or the page breaks, the usual cause is indentation (use two spaces, no tabs)
or a title containing a colon. Wrap such titles in quotes.

### Adding a photo
Upload the image into `assets/img/`, then set `photo: /assets/img/yourfile.jpg` at the top of `index.md`.

### Adding your CV
Upload the PDF into `assets/`, then set `cv_file: /assets/yourfile.pdf` in `_config.yml`.
A "Download CV" button and footer link appear automatically.

### Adding a new tab
Create a file like `teaching.md` starting with

```
---
layout: default
title: Teaching
permalink: /teaching/
---
```

and add `- title: Teaching` / `url: /teaching/` under `nav:` in `_config.yml`.

### Math
Pages support LaTeX through MathJax: write `$\nabla \cdot u = 0$` inline.
