# Begüm Ünal portfolio website

A simple static website: plain HTML and CSS, no builder needed.

## What's inside

- `index.html` : Home page with the project cards
- `about.html` : About me and contact
- `projects/stek.html` : STEK project page, password protected
- `projects/ewb-bolivia.html`, `projects/abellcart.html` : other project pages
- `assets/css/style.css` : All styling (2 fonts, 1 accent color)
- `assets/img/` : Photos, one folder per project

## Editing the STEK page

The unlocked source of the STEK page is NOT in this repository on purpose, because anyone can read a public repo.
It is kept in the private kit (`begum-portfolio-full-kit.zip`, folder `src/`). Edit `src/stek.html` there,
re-lock it at https://robinmoisson.github.io/staticrypt/ with the class password, and upload the result here as `projects/stek.html`.

## Add a new project

1. Copy `projects/abellcart.html` to `projects/new-project.html` and change the text.
2. Put its photos in `assets/img/new-project/` and replace the dashed TODO boxes with `<figure><img ...></figure>`.
3. In `index.html`, copy a project card and change the link, image, title and text.
