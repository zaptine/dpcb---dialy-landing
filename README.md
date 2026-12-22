<p align="center">
  <img src="assets/brand/icon-512.png" alt="Dream PC Build and IT Solutions Inc. logo" width="88" height="88">
</p>

<h1 align="center">Dialysis Management System: Landing Page</h1>

<p align="center">
  The marketing website for the Dream PC Build and IT Solutions Inc. dialysis management system.<br>
  One secure record for treatments, machines, stock, billing, PhilHealth, HR and payroll across every branch.
</p>

---

## Overview

This repository holds a single, self-contained static website. The page follows one day across a dialysis clinic network, from staff time in at 05:52 to the audit log at 23:59. Along the way it presents the product modules, the 5-minute product tour video and a demo request form.

The site has no build step, no server-side code and no third-party services. All libraries, fonts, images and the video are stored in `assets/`, so it runs on any static host.

## Highlights

- **Light and dark themes.** Light is the default. The header toggle switches to a dark theme that matches the product tour video, and the site remembers each visitor's choice.
- **Device mockups.** Product screens appear in MacBook and iPhone frames built in CSS. The hero shows the system's sign-in page.
- **Interactive Philippines map.** An inline SVG map with Dream PC Build branch pins and animated network lines. It zooms into a branch and opens that branch's report.
- **Live sample data.** The branch status bar, treatment floor, stock list and billing split update on their own to show how the system behaves.
- **One section per screen.** On desktop, scrolling settles on the nearest full section. Page Up, Page Down, the arrow keys and Space move from section to section.
- **Demo request form.** Each field is checked as it is filled in. The form explains how the details are used and confirms when the request has been sent.
- **Accessibility.** The page uses semantic HTML, labelled controls and a visible keyboard focus, and it honors the device's reduced-motion setting.

## Page sections

| Section | Content |
| --- | --- |
| Hero | Value statement, the sign-in page on a MacBook, live status of five sample branches |
| HR and payroll | Time in from the phone, attendance, licenses, leave, duty roster and payroll |
| Equipment | Hemodialysis machines and water treatment, with status and upcoming maintenance |
| Stock | Supplies that change only through recorded movements |
| Paper to system | Flow sheets and notebooks replaced by one treatment record |
| Platform | All modules on one record, including a live treatment floor |
| Billing and PhilHealth | Invoices split by payer, with claims tracked from filing to payment |
| Owner overview | Network-wide dashboard on desktop and mobile |
| Multi-branch | Interactive map of the Philippines with branch reports |
| Security | Access by role and by branch, approvals and the audit log |
| Product tour | The 5-minute video with chapter shortcuts |
| Rollout | Going live one branch at a time |
| FAQ | Common questions from owners, head nurses and finance teams |
| Request a demo | Contact form |

## Tech stack

| Area | Technology |
| --- | --- |
| Markup and styling | HTML and CSS, with theme colors as CSS custom properties |
| Animation | [GSAP](https://gsap.com) with ScrollTrigger, and [Motion](https://motion.dev) |
| Smooth scrolling | [Lenis](https://lenis.darkroom.engineering) |
| Typography | [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) for headings, [Geist](https://vercel.com/font) for body text |
| Map data | [Natural Earth](https://www.naturalearthdata.com), via [world-atlas](https://github.com/topojson/world-atlas) |

## Project structure

```
.
├── index.html          The full page: markup, styles and scripts
├── favicon.ico
└── assets/
    ├── brand/          Logo, favicons and app icon
    ├── fonts/          Self-hosted variable fonts and their @font-face rules
    ├── product/        Product photos with transparent backgrounds
    ├── screens/        System screenshots used in the device mockups
    ├── vendor/         GSAP, ScrollTrigger, Motion and Lenis
    └── video/          Product tour video and its poster image
```

## Running locally

Serve the folder with any static file server:

```bash
# Python 3
python3 -m http.server 8080

# or Node.js
npx serve .
```

Then open http://localhost:8080 in a browser.

## Deployment

Upload the repository contents as they are to any static host, such as GitHub Pages, Netlify, Vercel, Cloudflare Pages, Amazon S3 or an existing web server. There is nothing to build or install.

The tour video is about 50 MB. For faster loading on mobile networks, serve it from a CDN or replace it with a compressed copy before launch.

## Configuration

All settings are in `index.html`.

| Setting | Location | Purpose |
| --- | --- | --- |
| `DEMO_EMAIL` | Form script | Address that receives demo requests. Until it is set, the form only shows a confirmation on screen. |
| Theme colors | `:root` and `:root[data-theme="dark"]` blocks | Brand colors for the light and dark themes |
| Branch sample data | `BR` list in the hero script | Branch names, patient counts and station use in the status bar |
| Share preview | `og:` meta tags in `<head>` | Title, description and image shown when the link is shared |

## Launch checklist

- [ ] Set `DEMO_EMAIL`, or connect the form to the company's form service or API.
- [ ] Add a privacy notice to the demo form, in line with the Data Privacy Act of 2012.
- [ ] Compress the tour video or host it on a CDN.
- [ ] Change `og:image` to a full URL on the final domain.
- [ ] Test on real iOS and Android devices.

## Data and privacy

Every branch name, patient count, staff name, revenue figure and invoice on this page is **sample data** for demonstration. The site contains no real patient information and collects no data until a visitor submits the demo form.

## Third-party licenses

| Component | License |
| --- | --- |
| GSAP and ScrollTrigger | GreenSock Standard License |
| Motion | MIT License |
| Lenis | MIT License |
| Plus Jakarta Sans, Geist | SIL Open Font License 1.1 |
| Natural Earth map data | Public domain |

## Copyright

© 2026 Dream PC Build and IT Solutions Inc. All rights reserved.

The product name, logo, screenshots, product photography and tour video belong to Dream PC Build and IT Solutions Inc. and may not be reused without permission.
