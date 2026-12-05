# Online advertisement library

This folder is the exhibition's online image library. The website checks it when the page opens and automatically adds every supported image to the ad rotation.

## Supported formats
- JPG / JPEG
- PNG
- WEBP
- GIF
- AVIF
- SVG

## Add your own ads
1. Open this folder on GitHub.
2. Choose **Add file → Upload files**.
3. Upload your image files directly into this folder.
4. Commit the changes.

The 41 built-in ads remain as a fallback. The 22 starter artworks in this folder are original fictional campaign designs. The page will discover any additional supported image on its next reload, without code edits or local software. All ads keep their natural proportions using `contain`, so image edges are not cropped.

Keep image files directly inside this folder rather than in nested subfolders.
