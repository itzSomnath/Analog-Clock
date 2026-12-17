# Analog Clock

A real-time analog clock in HTML, CSS and JavaScript.

**Live demo:** https://itzsomnath.github.io/Analog-Clock/

## Overview

A clean analog clock face whose three hands follow your computer's time. The numbers are positioned with CSS custom properties and the hands are rotated from JavaScript every second.

## Features

- Live hour, minute and second hands
- Colour-coded hands (red, blue, white)
- Numbers laid out around the dial with CSS variables
- No libraries

## How it works

Every second `displayTime()` reads `new Date()` and turns it into angles: hours `30 × h + m / 2`, minutes `6 × m`, seconds `6 × s`. Each angle is applied with `transform: rotate(...)`.

## Built with

- HTML
- CSS
- JavaScript

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
Analog-Clock/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
