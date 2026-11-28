# Targad asjad

[![GitHub Pages](https://github.com/Gren-95/targad-asjad/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/Gren-95/targad-asjad/actions/workflows/pages/pages-build-deployment)
[![Live site](https://img.shields.io/badge/live-gren--95.github.io%2Ftargad--asjad-2563eb?logo=github)](https://gren-95.github.io/targad-asjad/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-none-lightgrey)
![Language](https://img.shields.io/badge/language-Estonian-0072CE)
![Last commit](https://img.shields.io/github/last-commit/Gren-95/targad-asjad)

A single-page website about smart homes ("Targad asjad" means "smart things" in Estonian): what a smart home is, which sensors it uses, and how they work. Built with HTML and Tailwind CSS only, without any JavaScript.

**Live site:** https://gren-95.github.io/targad-asjad/

[![Interactive image of the smart home model with clickable sensors](.github/preview.png)](https://gren-95.github.io/targad-asjad/#pilt)

## Features

- **What is a smart home** – a short explanation, examples, and the sensor → controller → actuator loop in three steps.
- **Interactive image** – 19 clickable hotspots on a photo of a plywood smart home model. Hover shows the part name; click jumps to its description.
- **12 sensors and 4 devices** – each card says what the part measures, how a smart home uses it, and links to Wikipedia ("Loe rohkem siin").
- **Navigation menu** – sticky header with links to every section, including the author.
- **Accessible and responsive** – works on mobile, keyboard focus is visible, and smooth scrolling is turned off for users who prefer reduced motion.

## How it works without JavaScript

| Behaviour | Technique |
| --- | --- |
| Clickable sensors on the photo | Absolutely positioned `<a href="#sensor-id">` links with percentage coordinates, so they scale with the image |
| Name appears on hover | Tailwind `group-hover:opacity-100` on a label inside each link |
| Selected card is highlighted | CSS `:target` (`target:ring-2`) |
| "Tagasi pildile" (back to image) link | Hidden by default, shown with `group-target/part:inline` |
| Cropped house photo | Same image file, cropped with `aspect-ratio` and `overflow: hidden` |

## Project structure

```
index.html          # The whole site: markup and the compiled Tailwind CSS inside a <style> tag
tarkmaja.JPG        # Photo of the smart home model and its sensors
.github/preview.png # Screenshot used in this README
```

The page has no external stylesheets, scripts, or fonts. The only other file it loads is `tarkmaja.JPG`.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Regenerate the CSS

The `<style>` tag holds Tailwind CSS v4 output that contains only the classes the page uses. If you add a new Tailwind class to the HTML, compile the CSS again:

```bash
printf '@import "tailwindcss" source(none);\n@source "./index.html";\n' > input.css
npx @tailwindcss/cli@4 -i input.css -o tailwind.css --minify
```

Then replace the contents of the `<style>` tag in `index.html` with `tailwind.css`, and delete `input.css` and `tailwind.css`.

## Author

Efe Marko Güldere ([@Gren-95](https://github.com/Gren-95)) – TalTech, 2026.

Sensor descriptions are based on the Wikipedia articles linked on the page.
