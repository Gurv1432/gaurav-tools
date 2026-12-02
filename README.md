# GAURAV TOOLS — PDF to JPEG Converter

A static, GitHub Pages-ready PDF-to-JPEG converter.

## Features
- Select or drag-and-drop multiple PDF files.
- Convert every page into an individual JPEG.
- Choose 100, 150, 200, or 300 DPI.
- Adjust JPEG quality.
- Download all converted pages in one ZIP file.
- Browser-side processing: PDFs are not uploaded to a server.

## Publish on GitHub Pages
1. Create a GitHub repository, for example `gaurav-tools`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

Your site will usually be available at:
`https://YOUR-USERNAME.github.io/gaurav-tools/`

## Notes
- An internet connection is required to load PDF.js and JSZip from jsDelivr CDN.
- PDF processing happens in the visitor's browser; files are not sent to your website.
- Very large PDFs or high DPI settings can use substantial browser memory. If conversion fails, try a lower DPI or fewer files at a time.
- Password-protected PDFs are not currently supported by this simple first version.
- This is a static frontend; no backend or paid server is required.
