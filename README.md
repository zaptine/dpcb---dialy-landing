<p align="center">
  <img src="assets/brand/icon-512.png" alt="Dream PC Build and IT Solutions Inc. logo" width="88" height="88">
</p>

<h1 align="center">Dialysis Management System: Landing Page</h1>

<p align="center">
  The marketing website for the Dream PC Build and IT Solutions Inc. dialysis management system.<br>
  One secure record for treatments, machines, stock, billing, PhilHealth, HR and payroll across every branch.
</p>

<p align="center"><a href="https://dialysis.dreampcbuild.com/">dialysis.dreampcbuild.com</a></p>

---

## Overview

This repository holds a static website with three pages: the landing page, a short documentation page and a privacy notice. It has no build step, no server-side code and no third-party services. All libraries, fonts, images and the video are stored in `assets/`, so it runs on any static host.

## Highlights

- **Light and dark themes.** Light is the default. The header toggle switches to a calm dark theme, and the site remembers each visitor's choice on every page.
- **Device mockups.** The hero shows the owner dashboard on a MacBook Pro and staff time in on an iPhone, both built in CSS.
- **Live branch dashboard.** The multi-branch section moves from branch to branch on a Philippines map and updates patients, stations, revenue and the week's sessions for each one.
- **One section per screen.** On desktop, each section fills the screen. A section rail and a progress bar show where the visitor is on the page.
- **Navigation.** A floating header with a product menu, a full-screen menu on mobile, and keyboard support throughout.
- **Documentation page.** A plain-language look at what each part of the system does, one topic at a time.
- **Demo request form.** Each field is checked as it is filled in, and the form explains how the details are used.
- **Accessibility.** Semantic HTML, labelled controls, a visible keyboard focus, and support for the device's reduced-motion setting.

## Pages

| Page | Content |
| --- | --- |
| `index.html` | Landing page |
| `docs.html` | Documentation: overview, roles, treatments, machines, stock, billing and PhilHealth, HR and payroll, multi-branch, security, getting started |
| `privacy.html` | Privacy notice for the website |
| `404.html` | Page not found |

## Landing page sections

| Section | Content |
| --- | --- |
| Hero | Value statement, the modules it covers, the owner dashboard on a MacBook and an iPhone |
| How it works | One treatment followed from check-in to the owner's report |
| Roles | What each role works on and what is blocked for it |
| Treatment floor | Stations, machines and their maintenance |
| Stock | Supplies that change only through recorded movements |
| Billing and PhilHealth | Invoices split by payer, with claims tracked from filing to payment |
| HR and payroll | Time in from the phone, licenses, leave and payroll |
| Multi-branch | Live dashboard per branch on a map of the Philippines |
| Security | Access by role and by branch, approvals, the audit log and backups |
| Rollout | Going live one branch at a time |
| Product tour | The 5-minute video with chapter shortcuts |
| FAQ | Common questions from clinics |
| Request a demo | Contact form |

## Tech stack

| Area | Technology |
| --- | --- |
| Markup and styling | HTML and CSS, with theme colors as CSS custom properties |
| Animation | [GSAP](https://gsap.com) with ScrollTrigger, and [Motion](https://motion.dev) |
| Hero background | [Three.js](https://threejs.org) |
| Typography | [Inter](https://rsms.me/inter/), self-hosted |

## Project structure

```
.
├── index.html          Landing page: markup, styles and scripts
├── docs.html           Documentation page
├── privacy.html        Privacy notice
├── 404.html            Page not found
├── vercel.json         Security headers, caching and clean URLs for Vercel
├── robots.txt
├── sitemap.xml
├── site.webmanifest
├── favicon.ico
└── assets/
    ├── brand/          Logo, favicons, app icon and share image
    ├── fonts/          Self-hosted Inter and its @font-face rules
    ├── product/        Product photos
    ├── screens/        System screenshots used in the mockups (sample data)
    ├── vendor/         GSAP, ScrollTrigger, Motion and Three.js
    └── video/          Product tour video and its poster image
```

## Running locally

Serve the folder with any static file server:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080 in a browser.

## Deployment

The site is deployed on Vercel. `vercel.json` sets the security headers (including the Content Security Policy), the cache rules and clean URLs, so `/docs` and `/privacy` work without `.html`.

It also runs on any other static host as it is. On another host, copy the headers from `vercel.json` into that host's configuration.

## Configuration

| Setting | Location | Purpose |
| --- | --- | --- |
| `DEMO_EMAIL` | Form script in `index.html` | Address that receives demo requests. Until it is set, the form only shows a confirmation on screen. |
| `__DPO_EMAIL__` | `privacy.html` | Contact address for privacy concerns |
| Theme colors | `:root` and `:root[data-theme="dark"]` blocks | Colors for the light and dark themes |

## Launch checklist

- [ ] Set `DEMO_EMAIL`, or connect the form to the company's form service or API.
- [ ] Replace `__DPO_EMAIL__` in `privacy.html` with the privacy contact address.
- [ ] Compress the tour video (about 50 MB) or serve it from a CDN.
- [ ] Test on real iOS and Android devices.

## Data and privacy

Every branch name, patient count, staff name, revenue figure and invoice on this site is **sample data** for demonstration. The site contains no real patient information and collects no data until a visitor submits the demo form.

## Third-party licenses

| Component | License |
| --- | --- |
| GSAP and ScrollTrigger | GreenSock Standard License |
| Motion | MIT License |
| Three.js | MIT License |
| Inter | SIL Open Font License 1.1 |

## Copyright

© 2026 Dream PC Build and IT Solutions Inc. All rights reserved.

The product name, logo, screenshots, product photography and tour video belong to Dream PC Build and IT Solutions Inc. and may not be reused without permission.
