# GAURAV TOOLS

A colorful, light-theme, GitHub Pages-ready tools directory.

## Included in this version
- Home page showing all tool cards and icons together.
- Each tool opens in a centered modal workspace.
- Close the workspace using the X button, clicking outside it, or pressing Escape.
- PDF to JPEG is functional: multiple PDFs, 100/150/200/300 DPI, JPEG quality slider, ZIP download.
- Other tool cards are visible as "Coming Soon" placeholders.
- Responsive layout for desktop and mobile.
- PDF processing happens in the visitor's browser; PDFs are not uploaded to a server.

## Publish with GitHub Pages
1. Create a repository, e.g. `gaurav-tools`.
2. Upload `index.html` to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the deployment to finish.

Site URL:
`https://YOUR-USERNAME.github.io/gaurav-tools/`

## Notes
- Internet is needed to load PDF.js and JSZip from jsDelivr CDN.
- Very large PDFs or high DPI settings can use substantial browser memory; try fewer files or lower DPI if a conversion fails.
- Password-protected PDFs are not supported in this first version.
- The "Coming Soon" cards are interface placeholders, not working converters yet.
