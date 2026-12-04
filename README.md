# White Background Maker

Drag and drop a photo, get it back on a clean white background. No database, no backend, no uploads. Everything runs in the browser.

## How it works

- Drag and drop (or click, or paste) an image.
- [`@imgly/background-removal`](https://github.com/imgly/background-removal-js) removes the background on your device.
- The cut-out is cropped to the subject and drawn on a white canvas.
- Download as JPG or PNG. Options: padding and square canvas.

## Run it

Open `index.html` in a browser, or host it free:

- **GitHub Pages**: repo Settings > Pages > Deploy from branch `main` / root.
- **Netlify / Vercel**: drag the folder in.

The first image downloads the AI model once (roughly 40-80 MB), then it is cached by the browser.

## Notes

- Needs an internet connection the first time (to fetch the library and model from a CDN).
- Very large photos can be slow on older phones.
- Hair, glass and fine edges may not be perfect.
