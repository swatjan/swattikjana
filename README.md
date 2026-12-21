# Photography portfolio

Pages: Overview (slideshow + all photos), Projects (one per folder), Info.
Thumbnail size toggle (S / M / L) like the reference site.

## Put it online (free, GitHub Pages)
1. Create a public repo (`YOUR-USERNAME.github.io` gives the cleanest address).
2. Upload `index.html`, `albums.json` and a `photos/` folder.
3. Settings -> Pages -> Deploy from a branch -> `main` / root -> Save.

## Add photos
photos/
  samsergunj/            <- each folder becomes a Project
    01-river-bank-at-dawn.jpg
  street-kolkata/
    tram-line.jpg

- Upload via github.com: Add file -> Upload files (drag whole folders).
- File names become captions; a leading number (`01-`) sets the order and is hidden.
- The first photo in each folder is the project cover and hero slide. The hero shows the first 3 projects.

## Edit your details
Change the `CONFIG` block at the top of `index.html` (name, bio, email, Instagram, protection options).

## Protecting your photos (read this)
The site adds deterrents: right-click/drag/save shortcuts blocked, printing blocked, the page blurs when the
window loses focus or PrintScreen is pressed, a faint (c) watermark over the page, and a watermark burned into the
full-size viewer. These stop casual saving. They CANNOT stop a determined person: screenshots on phones can't be
blocked by any website, and a public GitHub repo serves every image file at a public URL.

What actually protects you:
- Upload web-size copies only (about 1600 px on the long edge, JPEG quality 70-80). Keep full-resolution originals offline.
- Burn a small watermark into the files you upload for your best work.
- Add your copyright notice and licensing terms on the Info page.
- If you need real access control, use a password-protected gallery service instead of a public repo.
