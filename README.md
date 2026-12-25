<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/banner-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light-phone.svg">
  <img alt="PosterCraft BD: Logo on. Banner done.. Put a logo on a ready banner, move it, save the picture. All in the browser." src=".github/readme/banner-light.svg" width="100%">
</picture>

<img alt="React 19" src=".github/readme/pill-react-19.svg" height="26"> <img alt="TypeScript" src=".github/readme/pill-typescript.svg" height="26"> <img alt="No upload" src=".github/readme/pill-no-upload.svg" height="26"> <img alt="PNG, JPEG, WebP" src=".github/readme/pill-png-jpeg-webp.svg" height="26">

A small tool for a team that makes the same welcome banner again and again, each time with another logo.

## Start

```bash
git clone https://github.com/AnubhavChaturvedi-GitHub/postercraft-bd.git
cd postercraft-bd && npm install
npm run dev
```

## How it works

<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/how-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/how-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/how-light-phone.svg">
  <img alt="How it works: 1. Choose: One of four ready banners. 2. Add: Your logo comes to the middle, never larger than 80%. 3. Clean: If you want, a small AI model cuts out the background. 4. Save: Drag it, size it, download the picture." src=".github/readme/how-light.svg" width="100%">
</picture>

**The interesting part:** the background remover is a real neural network, and it runs inside your browser tab. The first time it downloads the model, after that your picture is worked on by your own computer. It is not uploaded.

## Good to know

- The finished picture is 1280 by 720, as large as the banners.
- One logo at a time, and no text tool.
- The four banners in `public/backgrounds` are made for one academy. Put your own pictures there, with the same file names.

There is no licence file yet. The background remover is [@imgly/background-removal](https://github.com/imgly/background-removal-js) (AGPL 3.0): if you put this tool online for others, read its licence first.

---

<sub>The disc on top is a row of still drawings and one line of CSS. <a href="https://github.com/AnubhavChaturvedi-GitHub">See how it moves</a>. Made by Anubhav Chaturvedi in Bengaluru, India · <a href="https://www.youtube.com/@NetHyTech">YouTube</a> · <a href="https://www.linkedin.com/in/anubhav-chaturvedi-/">LinkedIn</a></sub>
