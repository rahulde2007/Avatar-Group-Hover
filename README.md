<h1 align="center">Avatar Group Hover</h1>

<p align="center">A lightweight, dependency-free avatar group with a responsive staggered lift and scale effect on hover.</p>

<div align="center">

 [![HTML5](https://img.shields.io/badge/HTML5-orange?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-blue?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-yellow?logo=javascript&logoColor=222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

</div>

## Features

- Overlapping circular avatars with a compact “+2” overflow indicator.
- Hovering an avatar lifts and slightly enlarges it while nearby avatars shift with a distance-based falloff.
- Smooth enter and return easing, with CSS custom properties for motion tuning.
- Pure black page and stage backgrounds with high-contrast text and subtle avatar borders.
- Honors the `prefers-reduced-motion` media query.
- Self-contained avatar images; no external image requests or runtime dependencies.

## Tech Stack

- HTML5
- CSS3
- JavaScript

## Project Setup

Clone the repository using its Git URL:

```bash
git clone <repository-url>
cd "Avatar Group Hover"
```

Replace `<repository-url>` with the URL of your repository. This project has no package installation or build step. To preview it locally, run:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser. Alternatively, open `index.html` directly or use a local development server such as the VS Code Live Server extension.

## Integration Guide

1. Copy `style.css` and `script.js` into your website and include the stylesheet in the document head:

   ```html
   <link rel="stylesheet" href="style.css">
   ```

2. Add the component markup. Each `.p11-avatar` is one hover target; use an `<img>` for an avatar and an optional final `.p11-avatar-more` for the overflow count:

   ```html
   <div class="card" data-proto-card data-cat="effects">
     <div class="card-stage">
       <div class="stage-inner p11-stage-inner">
         <div class="p11-avatars" data-proto-avatars>
           <div class="p11-avatar" data-index="0">
             <img src="avatar.webp" alt="Person" width="32" height="32">
           </div>
           <div class="p11-avatar" data-index="1">
             <img src="another-avatar.webp" alt="Another person" width="32" height="32">
           </div>
           <div class="p11-avatar p11-avatar-more" data-index="2">+2</div>
         </div>
       </div>
     </div>
   </div>
   ```

3. Load `script.js` after the markup or with `defer`. It initializes every `[data-proto-avatars]` group and attaches `mouseenter` and `mouseleave` handlers to the avatar group.

   ```html
   <script src="script.js" defer></script>
   ```

The `body` centering and black page background in `style.css` are for this standalone demo; adjust or remove those page-level rules when embedding the component in an existing layout.

## Customization

The main design tokens are declared in `:root` in `style.css`. Theme colors are `--text`, `--stage-bg`, `--stage-fg`, `--stage-muted`, `--stage-border`, `--stage-surface`, `--stage-accent`, and `--stage-on-accent`. The current page uses a pure black background and white/light-gray foreground and border colors.

Motion is controlled by `--ease-smooth-out`, `--p11-dur`, `--p11-ease-in`, `--p11-ease-out`, `--p11-lift`, `--p11-falloff`, and `--p11-scale`. The script reads the lift, falloff, scale, and easing values when hover events occur. The `--font-sans` token controls typography.

Override the tokens in your own stylesheet to adapt the component:

```css
:root {
  --text: #f5f5f5;
  --stage-bg: #000000;
  --stage-fg: #ffffff;
  --stage-muted: #a3a3a3;
  --stage-border: rgba(255, 255, 255, 0.16);
  --stage-surface: #000000;
  --stage-accent: #ffffff;
  --stage-on-accent: #000000;
  --p11-dur: 320ms;
  --p11-lift: -4px;
  --p11-falloff: 0.45;
  --p11-scale: 1.05;
}
```

<div align="center">

<h2 align="center">Author</h2>

<p align="center"><strong>RAHUL DE</strong></p>

<h2 align="center">License</h2>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a></p>

<p align="center"><strong>Created with ❤️ by RAHUL DE</strong></p>

</div>
