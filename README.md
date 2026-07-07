# Impromate — IT Consulting Company Website

A WordPress website built for a fictional IT consulting company, developed as part of a university project and hosted on Pantheon's WebOps platform.

🔗 **Live site:** [live-impromate.pantheonsite.io](https://live-impromate.pantheonsite.io/)

![Homepage screenshot](screenshots/homepage.png)

## Overview

Impromate is a fictional IT consulting company. The site includes a homepage, Services, About Us, Contact, Newsletter, and Privacy Policy pages, along with a working contact/newsletter form.

## Tech Stack

- **CMS:** WordPress
- **Hosting:** [Pantheon](https://pantheon.io/) (WebOps platform, Git-based deployment)
- **Theme:** Twenty Twenty-Four (WordPress default theme)
- **Plugins:**
  - [WPForms Lite](https://wpforms.com/) — contact and newsletter signup forms
  - [Create Block Theme](https://wordpress.org/plugins/create-block-theme/) — Site Editor customization and theme structure

## Site Structure

- **Header** — site name/logo (links to homepage) and navigation to all 5 subpages
- **Main content** — company information, services, and contact details
- **Footer** — link to the university department, and an educational-project disclaimer

## What I Built

- Configured the full page structure and navigation in the WordPress Site Editor
- Set up and styled a contact form and newsletter signup using WPForms Lite
- Used Create Block Theme to customize the Twenty Twenty-Four theme's layout, colors, and templates directly through the block editor
- Deployed and managed the site through Pantheon's Dev → Test → Live workflow

## Challenges & Solutions

**Limited flexibility in the default editing tools.** WordPress's out-of-the-box customization options were fairly restrictive for tailoring the theme to the brand. This was addressed by installing **Create Block Theme**, which exposed more granular control over templates and styling directly from the Site Editor, without needing to touch theme code manually.

**Choosing a theme.** Several third-party themes were tested, but they added complexity without meaningfully improving functionality. **Twenty Twenty-Four** was chosen instead for its simplicity, stability, and long-term support as a WordPress core theme — a deliberate trade-off of "fancy" for "maintainable."

**Form functionality.** Built-in form options were minimal. **WPForms Lite** was added to support styled, configurable forms (button styles, colors, field types) without custom development.

## Screenshots

| Homepage | Services Page | Contact Form |
|---|---|---|
| ![Homepage](screenshots/homepage.png) | ![Services](screenshots/services.png) | ![Contact form](screenshots/contact-form.png) |

| Mobile view |
|---|
| ![Mobile](screenshots/mobile.png) |

## About This Project

This is an educational website built by a student of the Department of Applied Informatics, University of Macedonia, as part of a course assignment. It is not a real commercial entity.

---

**Author:** [Theocharis Exizidis]
