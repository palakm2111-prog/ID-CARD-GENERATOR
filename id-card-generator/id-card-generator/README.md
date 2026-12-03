# College ID Card Generator

A browser-based ID card maker built with plain HTML, CSS and JavaScript. No frameworks, no build step, no server.

## Features
- Live preview of the front and back of the card
- Photo upload (stays in your browser, nothing is uploaded)
- Custom college name, student details and card color
- Barcode generated from the roll number
- Download either side as a PNG
- Print both sides at ID-card size
- Light and dark interface themes

## Customize
Open `index.html` and edit:
- Default form values in the `<input>` tags near the top of the `<body>`
- Card layout and text in the `draw()` function inside the `<script>` tag
- Interface colors in the `:root` block of the `<style>` tag

## Run it
Open `index.html` in any browser.

## Host it free with GitHub Pages
1. Push this folder to a GitHub repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## License
MIT
