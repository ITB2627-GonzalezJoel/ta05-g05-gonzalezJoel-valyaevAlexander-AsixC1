# ta05-g05-gonzalezJoel-valyaevAlexander-AsixC1


<div align="center">

# Personal Portfolio · TA05 Web: HTML, CSS and JavaScript

**CFGS Network Systems Administration (ASIX) · Modules 0373 · 1665 · 170 · Academic year 26/27**

![HTML5](https://img.shields.io/badge/HTML5-semantic-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-responsive-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-181717?logo=github&logoColor=white)
![Status](https://img.shields.io/badge/status-submitted-success)

### [View the live portfolio](https://<username>.github.io/<repository>/)

*Institut Tecnològic de Barcelona · [itb.cat](https://www.itb.cat/)*

</div>

---

> **Before submitting:** replace every text between `<...>` (username, repository, partner, group, projects, JS features…) with your real data and delete this notice.

*Also available in Catalan: [README.ca.md](README.catalan.md)*

## Table of contents

1. [Overview](#overview)
2. [Authors](#authors)
3. [Demo and links](#demo-and-links)
4. [Initial design](#initial-design)
5. [Project structure](#project-structure)
6. [HTML architecture](#html-architecture)
7. [Pages](#pages)
8. [JavaScript features](#javascript-features)
9. [Contact form](#contact-form)
10. [CSS and responsive design](#css-and-responsive-design)
11. [Accessibility and best practices](#accessibility-and-best-practices)
12. [Running it locally](#running-it-locally)
13. [Deploying to GitHub Pages](#deploying-to-github-pages)
14. [Requirements checklist](#requirements-checklist)
15. [Learning outcomes covered](#learning-outcomes-covered)
16. [Personal contributions](#personal-contributions)
17. [Resources and credits](#resources-and-credits)

---

## Overview

This repository contains the **personal portfolio** built for assignment **TA05 – Web: HTML, CSS** of the module *0373 Markup Languages*.

The project is a multi-page website written in **semantic HTML5**, styled with an **external CSS file** and made interactive with **vanilla JavaScript** (no frameworks). It presents who I am, what I can do and which projects I have developed. It follows a ***mobile-first*** approach and is published on **GitHub Pages**.

> The work was done in pairs: the team shares the design and features, but **each member publishes their own portfolio with their own data**.

## Authors

| Role | Name | GitHub |
| --- | --- | --- |
| Author of this portfolio | **Joel González** | [`@<username>`](https://github.com/<username>) |
| Team partner | `<First Last>` | [`@<partner-username>`](https://github.com/<partner-username>) |

- **Class group:** `<A / B / C / D>`
- **Instructors:** Javier Amaya · Meritxell Durany
- **Project name:** `taXX-gXX-surnameName-surnameName-classGroup`

## Demo and links

| Resource | Link |
| --- | --- |
| Live website (public URL) | `https://<username>.github.io/<repository>/` |
| Repository | `https://github.com/<username>/<repository>` |
| Initial sketch | [`docs/sketches/`](docs/sketches/) |
| HTML tag tree | [See the architecture section](#html-architecture) |

## Initial design

Before writing any code, the visual structure of the pages was sketched (by hand or with a tool such as Canva).

| Home page | Project detail | Project list | Contact |
| :---: | :---: | :---: | :---: |
| ![Home sketch](docs/sketches/home.png) | ![Detail sketch](docs/sketches/detail.png) | ![List sketch](docs/sketches/list.png) | ![Contact sketch](docs/sketches/contact.png) |

> Note: add the images to `docs/sketches/` or adjust the paths.

## Project structure

```text
taXX-gXX-surnameName-surnameName-classGroup/
│
├── index.html                  # Home page (intro + 2 featured projects)
├── README.md
├── README.ca.md
│
├── pages/
│   ├── project-1.html          # Detail of featured project 1
│   ├── project-2.html          # Detail of featured project 2
│   ├── projects.html           # List of all projects
│   └── contact.html            # Contact form
│
├── css/
│   └── style.css               # Single external stylesheet
│
├── js/
│   └── main.js                 # JavaScript features
│
├── img/                        # Logo, photos and project screenshots
│
└── docs/
    └── sketches/               # Initial sketch and tag tree
```

> Adjust the tree so it matches your final folder exactly.

## HTML architecture

Every page uses **semantic tags** and shares the same header and footer to keep the site consistent.

### Home page skeleton

| Block | Tag | Content |
| --- | --- | --- |
| Metadata | `<head>` | `charset`, `viewport`, `description`, `author`, title, link to `style.css` |
| Header | `<header>` | Logo + navigation menu (`<nav>`) |
| Content | `<main>` | `<section>`, `<article>` and `<aside>` |
| Footer | `<footer>` | Copyright and social links |

### HTML tag hierarchy tree (root: `<main>` of the home page)

```mermaid
graph TD
    main[main]
    main --> s1[section#intro]
    main --> s2[section#featured-projects]
    main --> s3[section#skills]
    main --> a1[aside#quick-contact]

    s1 --> h1[h1]
    s1 --> p1[p]
    s1 --> img1[img]

    s2 --> h2[h2]
    s2 --> art1[article.project]
    s2 --> art2[article.project]
    art1 --> t1[h3]
    art1 --> d1[p]
    art1 --> l1["a.btn → detail"]
    art2 --> t2[h3]
    art2 --> d2[p]
    art2 --> l2["a.btn → detail"]

    s3 --> h2b[h2]
    s3 --> ul[ul > li]

    a1 --> pa[p]
    a1 --> la["a.btn"]
```

> Note: edit the diagram so it reflects the real tree you worked out beforehand.

## Pages

| # | Page | File | Description |
| --- | --- | --- | --- |
| 1 | **Home** | `index.html` | Personal introduction and **2 featured projects**, each linked to its detail page. |
| 2 | **Featured project 1** | `pages/project-1.html` | Full description: goal, technologies, screenshots and outcome. |
| 3 | **Featured project 2** | `pages/project-2.html` | Full description: goal, technologies, screenshots and outcome. |
| 4 | **All projects** | `pages/projects.html` | Complete list; the **first two** link to their detail page. |
| 5 | **Contact** | `pages/contact.html` | Form with data validation. |

### Featured projects

1. **`<Project 1 name>`** – `<short description>` · Technologies: `<...>`
2. **`<Project 2 name>`** – `<short description>` · Technologies: `<...>`

## JavaScript features

The project implements **three features** in vanilla JavaScript (`js/main.js`):

| # | Feature | Description | Technique |
| --- | --- | --- | --- |
| 1 | `<Light / dark mode>` | Switches the site theme and remembers the preference. | `classList.toggle`, `localStorage` |
| 2 | `<Hamburger menu>` | Opens and closes the navigation menu on mobile. | `click` events, `aria-expanded` |
| 3 | `<Form validation>` | Validates the data before sending and shows errors. | Regular expressions, `addEventListener` |

> Replace the rows with the features you actually implemented (other ideas: project filter by category, back-to-top button, animated counter, lightbox gallery, typewriter effect…).

## Contact form

The form validates data **with both HTML5 attributes and JavaScript**:

| Field | Control | Pattern / Rule |
| --- | --- | --- |
| Name | `required`, `minlength` | Letters and spaces only: `^[A-Za-zÀ-ÿ·'\s]{2,50}$` |
| Email | `type="email"`, `required` | `^[^\s@]+@[^\s@]+\.[^\s@]{2,}$` |
| Phone (optional) | `type="tel"`, `pattern` | `^(\+34)?[6-9][0-9]{8}$` |
| Subject | `required` | Between 3 and 80 characters |
| Message | `required`, `minlength` | At least 10 characters |
| Privacy | `checkbox required` | Must be accepted to submit |

Errors are shown inline, below each field, with clear and accessible messages (`aria-live`).

## CSS and responsive design

A single external file: [`css/style.css`](css/style.css).

- **CSS variables** (`:root`) for colors, typography and spacing.
- Styles defined for **headings, paragraphs, buttons, forms, lists and images**.
- Use of **colors, typography, margins, padding and positioning** (Flexbox and/or Grid).
- **Links styled as buttons** that change on hover (`:hover`) and on focus (`:focus-visible`); they are the ones that lead to the detail pages.
- **Responsive design** using a *mobile-first* approach and *media queries*:

| Device | Range | Behavior |
| --- | --- | --- |
| Mobile | < 600 px | Single column, collapsible menu |
| Tablet | 600 – 992 px | Cards in two columns |
| Desktop | > 992 px | Full layout, horizontal menu |

## Accessibility and best practices

- Semantic tags on **all** pages (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`).
- Descriptive `alt` attribute on every image.
- Correct heading hierarchy (a single `<h1>` per page).
- Sufficient color contrast and full keyboard navigation.
- A `<label>` associated with every form field.
- Indented, commented code with consistent class names.
- Validated with the [W3C Markup Validator](https://validator.w3.org/) and the [W3C CSS Validator](https://jigsaw.w3.org/css-validator/).

| Check | Result |
| --- | --- |
| HTML validator (W3C) | No errors |
| CSS validator (W3C) | No errors |
| Lighthouse (Performance / Accessibility / SEO) | `<xx>` / `<xx>` / `<xx>` |

## Running it locally

**Requirements:** a modern browser, [Visual Studio Code](https://code.visualstudio.com/) and the **Live Server** extension.

```bash
# 1. Clone the repository
git clone https://github.com/<username>/<repository>.git

# 2. Enter the folder
cd <repository>

# 3. Open it in VS Code
code .
```

4. Right-click `index.html` → **Open with Live Server**.
5. The browser will open at `http://127.0.0.1:5500/`.

> You can also open `index.html` directly in the browser, but Live Server reloads changes automatically.

## Deploying to GitHub Pages

1. Push the project to the repository (`git add . && git commit -m "TA05 submission" && git push`).
2. On GitHub, go to **Settings → Pages**.
3. Under *Build and deployment*, select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then save.
5. After a couple of minutes the site will be available at:

```text
https://<username>.github.io/<repository>/
```

## Requirements checklist

### Minimum content

- [x] Home page with general information and **2 featured projects**
- [x] Each featured project links to a **detail page** with its description
- [x] Page with the **list of all projects** (the first two linked to their detail page)
- [x] **Contact form** with data validation (patterns)
- [x] **3 JavaScript features**

### HTML structure

- [x] `<head>` with **META** data
- [x] `<header>` with logo and navigation menu
- [x] `<main>` with `<section>`, `<article>` and `<aside>`
- [x] `<footer>` with copyright or social links
- [x] Header and footer reused on the other pages
- [x] Semantic tags on all pages

### CSS

- [x] External `style.css` file
- [x] Styles for headings, paragraphs, buttons and forms
- [x] Colors, typography, margins, padding and positioning
- [x] Button-style links with a `:hover` effect
- [x] **Responsive** design (desktop and mobile)

### Submission (Classroom)

- [x] Public URL of the published site
- [x] Folder `taXX-gXX-surnameName-surnameName-classGroup.zip`
- [x] Link to the Git repository
- [x] Coherent `README` for the project *(this file)*
- [x] Initial sketch of the page
- [x] HTML tag tree prepared beforehand
- [ ] Technical presentation (max. **4 minutes** per team)

## Learning outcomes covered

| LO | Description | How it is covered in this project |
| --- | --- | --- |
| **LO1** | Recognize the characteristics of markup languages | Analysis and interpretation of my own HTML/CSS code |
| **LO2** | Use markup languages to transmit and present information on the web | Semantic document structure and element identification |
| **LO3** | Access and manipulate web documents with client-side scripting | DOM manipulation with JavaScript |
| **LO4** | Set up document validation mechanisms | W3C validation and form patterns |

**Transversal skills (30 %):** autonomy, innovation, work organization, responsibility and teamwork.

## Personal contributions

Beyond the minimum content, the following improvements were added:

- `<Dark mode with persistence>`
- `<Smooth animations as elements appear>`
- `<Skills section with progress bars>`
- `<Another personal improvement>`

## Resources and credits

- [MDN Web Docs](https://developer.mozilla.org/en-US/) – HTML, CSS and JS reference
- [W3C Validator](https://validator.w3.org/) – code validation
- [GitHub Pages](https://pages.github.com/) – hosting
- [Google Fonts](https://fonts.google.com/) – typefaces `<font name>`
- Icons: `<Font Awesome / Heroicons / ...>`
- Images: `<source or author>`

---

<div align="center">

**Joel González** · ASIX · Institut Tecnològic de Barcelona · Academic year 2026/27

`<email>` · [GitHub](https://github.com/ITB2627-GonzalezJoel
) · [LinkedIn](https://linkedin.com/in/<username>)

</div>
