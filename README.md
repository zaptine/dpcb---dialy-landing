# Dream PC Build dialysis system landing page

A static landing page for the Dream PC Build dialysis management system. It is built with HTML, GSAP with ScrollTrigger, Motion, Three.js and Lenis. All libraries, fonts, screenshots and the product tour video are in `assets/`.

## Run locally

The page uses ES modules, so open it through a local server rather than by double-clicking `index.html`:

```
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Before publishing

- Set `DEMO_EMAIL` in `index.html` to the address that should receive demo requests. Until it is set, the form only shows a confirmation on screen.
- The network band, treatment floor, revenue bars and invoice amounts use sample data.
