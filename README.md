<div align="center">

# ✂️ REMOVE ANYTHING

**Remove the background from any image in seconds.**
Free. No sign-up. No watermark. Your photos never leave your device.

[**Live demo**](https://YOUR-PROJECT.vercel.app) · [Report a bug](https://github.com/mdsadiulhaque/REMOVE-ANYTHING/issues) · [Request a feature](https://github.com/mdsadiulhaque/REMOVE-ANYTHING/issues)

![Static site](https://img.shields.io/badge/site-static%20HTML-2f5bff)
![Hosted on Vercel](https://img.shields.io/badge/hosted%20on-Vercel-000000)
![No backend](https://img.shields.io/badge/backend-none-0f8a5f)
![Privacy](https://img.shields.io/badge/uploads-zero-0f8a5f)

</div>

---

## Table of contents

- [About](#about)
- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Deploy to Vercel](#deploy-to-vercel)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [Troubleshooting](#troubleshooting)
- [Privacy](#privacy)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

---

## About

**REMOVE ANYTHING** is a free background remover that runs entirely in your browser. Drop in a photo of a person, a product, a pet or a logo, and get back a clean PNG with a transparent background.

There is no server, no account and no upload step. The AI model is downloaded once, cached by your browser, and runs locally on your own device. That keeps your images private and keeps the project free to host.

## Features

| | Feature | Details |
|---|---|---|
| 🖼️ | **One-step removal** | Drag and drop, click to choose a file, or paste an image with `Ctrl + V` |
| 🔍 | **Before / after slider** | Drag across the image to compare the original with the result |
| 🎨 | **Background choices** | Download with a transparent, white, black or fully custom colour background |
| 📐 | **Original resolution** | The exported PNG keeps the size of the image you uploaded |
| 🔒 | **Private by design** | Processing happens on-device, nothing is sent to a server |
| 🌗 | **Light and dark mode** | Follows your system theme automatically |
| 📱 | **Responsive** | Works on phones, tablets and desktops |
| ♿ | **Accessible** | Keyboard operable, visible focus states, respects reduced-motion settings |

**Supported input formats:** PNG, JPG / JPEG, WebP
**Output format:** PNG

## How it works

```
 Your image ──► Browser (WebAssembly + ONNX model) ──► Transparent PNG
                         │
                         └── nothing is uploaded anywhere
```

1. You choose an image. It is read in memory with the browser's `File` API.
2. The open-source library [`@imgly/background-removal`](https://github.com/imgly/background-removal-js) loads an image-segmentation model and runs it with WebAssembly.
3. The model predicts which pixels belong to the foreground and returns a PNG with the background made transparent.
4. If you pick a solid background, the page composites the cut-out onto that colour with a `<canvas>` before download.

> **Note:** the first image takes longer because the model has to be downloaded (roughly 40–80 MB). After that it is served from your browser cache and processing is much faster.

## Quick start

The whole app is one static file, so there is nothing to install or build.

### Run locally

Browsers block ES modules on `file://` URLs, so serve the folder over HTTP instead of double-clicking the file.

```bash
git clone https://github.com/mdsadiulhaque/REMOVE-ANYTHING.git
cd REMOVE-ANYTHING

# pick any one of these
python3 -m http.server 3000
# or
npx serve .
```

Then open **http://localhost:3000**.

## Deploy to Vercel

This repository is a plain static site, so deployment needs no build step.

1. Push this repository to GitHub, with `index.html` at the **root** of the repo.
2. Go to [vercel.com](https://vercel.com) and choose **Add New → Project**.
3. Import the `REMOVE-ANYTHING` repository.
4. Use these settings:

   | Setting | Value |
   |---|---|
   | Framework Preset | **Other** |
   | Root Directory | `./` |
   | Build Command | *(leave empty)* |
   | Output Directory | *(leave empty)* |

5. Click **Deploy**.

Every `git push` to `main` now redeploys the site automatically.

**Using a custom `.vercel.app` name:** in Vercel go to **Settings → Domains** and add the name you want, for example `remove-anything.vercel.app`, if it is still available.

## Usage

1. Open the site.
2. Add an image by dragging it onto the drop area, clicking to choose a file, or pasting from your clipboard.
3. Wait while the model loads (first time only) and the background is removed.
4. Drag the slider to compare the original and the result.
5. Pick a background: transparent, white, black or any custom colour.
6. Click **Download PNG**.

**Tips for the best results**

- Use images where the subject is clearly separated from the background.
- Good lighting and a sharp subject give cleaner edges.
- Very large photos work, but they need more memory and take longer on older phones.

## Project structure

```
REMOVE-ANYTHING/
├── index.html     # the entire app: markup, styles and scripts
└── README.md      # this file
```

## Tech stack

- **HTML, CSS and vanilla JavaScript** (ES modules), with no framework and no build step
- **[@imgly/background-removal](https://github.com/imgly/background-removal-js)** `1.5.5` for in-browser background removal
- **WebAssembly / ONNX Runtime Web** to run the model on-device
- **Canvas API** for compositing solid-colour backgrounds
- **Google Fonts** (Bricolage Grotesque) for typography
- **Vercel** for static hosting

## Troubleshooting

<details>
<summary><b>The Vercel site shows <code>404 NOT_FOUND</code></b></summary>

`index.html` is not at the root of the repository. Open the repo on GitHub and check that `index.html` is visible on the first page, not inside a sub-folder. If it is in a folder, either move it to the root, or set **Settings → General → Root Directory** in Vercel to that folder and redeploy. Also make sure **Output Directory** is empty and the preset is **Other**.
</details>

<details>
<summary><b>"Couldn't process this image" appears</b></summary>

The page shows the real error message next to this text. Common causes:

- The model download is blocked or very slow on your network. Try another connection or turn off a VPN or ad blocker, then reload.
- The image is very large and the device ran out of memory. Try a smaller image.
- An old cached copy of the site is running. Hard-refresh with `Ctrl + Shift + R`.

You can also press `F12`, open the **Console** tab and look for the red error line.
</details>

<details>
<summary><b>The first image is very slow</b></summary>

That is expected. The model is downloaded on first use and cached. Later images start much faster.
</details>

<details>
<summary><b>It works locally but not when I open the file directly</b></summary>

Serve it with a local web server (see [Run locally](#run-locally)). ES modules do not load from `file://`.
</details>

## Privacy

- Images are processed **on your device**. They are not uploaded, stored or logged by this project.
- The page loads the processing library and model files from public CDNs, so your browser makes requests to those hosts. Those requests do not contain your images.
- There are no accounts, cookies or analytics in this project.

## Roadmap

- [ ] Batch mode, so several images can be processed at once
- [ ] Edge refinement brush to restore or erase small areas
- [ ] Drop shadow and gradient background options
- [ ] JPG and WebP export
- [ ] Bengali and English language switch
- [ ] Installable PWA with offline support
- [ ] Bundled model files with npm and Vite, to avoid CDN dependency

## Contributing

Contributions, ideas and bug reports are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-idea`
3. Commit your changes: `git commit -m "Add my idea"`
4. Push the branch: `git push origin feature/my-idea`
5. Open a pull request

## Credits

- [IMG.LY](https://img.ly) for the open-source [`background-removal-js`](https://github.com/imgly/background-removal-js) library
- [ONNX Runtime Web](https://onnxruntime.ai/) for running the model in the browser
- [Vercel](https://vercel.com) for hosting

## License

Released under the MIT License. See `LICENSE` for details.

Note that `@imgly/background-removal` is a third-party library with its own license, so check its terms if you plan to use this project commercially.

---

<div align="center">

Made by [@mdsadiulhaque](https://github.com/mdsadiulhaque)

If this tool saved you time, consider giving the repo a ⭐

</div>
