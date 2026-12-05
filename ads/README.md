# Online advertisement folder

Upload advertisement images into this folder using GitHub's website.

## Supported formats
- JPG / JPEG
- PNG
- WEBP
- GIF
- AVIF

## How it works
The exhibition automatically checks this public folder when the page opens and adds every supported image to the ad rotation. You do not need to edit `index.html`.

The original 41 built-in ads remain available as a fallback. New images are displayed using their natural proportions with `contain`, so the page does not crop their edges.

Keep each image file directly inside this folder (not inside another subfolder).
