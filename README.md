# Personal website

A small Jekyll site that GitHub Pages builds for you. No build tools needed on your machine.

```
_config.yml            site title, URL, your links  ← edit USERNAME here
_layouts/default.html  page frame (header, nav, footer)
_layouts/post.html     blog post layout
index.md               About (home page)
publications.md        Publications
blog.html              list of posts
_posts/                published posts: YYYY-MM-DD-title.md
_drafts/               unpublished drafts (never built by GitHub Pages)
assets/                style.css, favicon, images
```

## Put it online (about 15 minutes)

1. **GitHub account.** Create one at github.com if you don't want to use an existing one.
   The username becomes part of the address: `https://USERNAME.github.io`.
2. **Repository.** Create a new **public** repository named exactly `USERNAME.github.io`.
3. **Edit `_config.yml`.** Replace both `USERNAME` placeholders with your GitHub username.
4. **Upload the files.** Either drag the contents of this folder into the repository on github.com
   ("Add file" → "Upload files"), or with git:
   ```
   git init
   git add .
   git commit -m "First version of my website"
   git branch -M main
   git remote add origin https://github.com/USERNAME/USERNAME.github.io.git
   git push -u origin main
   ```
5. **Turn on Pages.** In the repository: Settings → Pages → Source: "Deploy from a branch",
   Branch: `main`, folder `/ (root)`. After a minute or two the site is live at `https://USERNAME.github.io`.

## Optional: your own domain

Buy a domain (e.g. `jakobstadelmann.com`, about €10–15/year), then in Settings → Pages enter it
under "Custom domain" and follow GitHub's instructions for the DNS records. Tick "Enforce HTTPS".
Then set `url` in `_config.yml` to your domain.

## Writing a post

Create `_posts/2027-03-15-my-title.md`:

```
---
layout: post
title: "My title"
subtitle: "Optional one-line summary."
---

Text in Markdown...
```

Commit and push; GitHub Pages rebuilds automatically.

## Before you publish

- The CV PDF is deliberately not included: make a web version **without your phone number**
  and with the Publications section, put it at `assets/cv.pdf`, and add a link on the home page.
- On the Publications page, replace the PDF link with the paper's DOI or handle link from the
  GI Digital Library once you have it, and add the venue name.
- Check with your manager that the Ericsson sentences on the home page are fine to publish.
