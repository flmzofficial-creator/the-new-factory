# Product artwork library

Each Pakistani product has its own folder. Put the 15 approved AI-generated campaign images in that product's `variations/` folder.

## Folder convention

```
products/
  sooper/variations/01-pop-art.webp
  sooper/variations/02-warhol-grid.webp
  ...
  sooper/variations/15-colour-field.webp
  tapal/variations/
  shan/variations/
  olpers/variations/
  pakola/variations/
  kurkure/variations/
  national/variations/
  roohafza/variations/
```

Supported formats: JPG, JPEG, PNG, WEBP, GIF, AVIF and SVG.

Use numbered filenames from 01 to 15 so the wall plays each product collection in a predictable order. Recommended artwork ratio: portrait 4:5. Always provide an authentic product-package reference to the image model and review spelling, logo and packaging before publishing.

The exhibition reads the folders through the GitHub Contents API. No manual image list is required. The original `ads/` folder remains the legacy archive and is loaded separately.

## AI generation

Open AI STUDIO in the exhibition, select a product and copy/download the 15 art-direction prompts. Generate the images with an image-generation provider, then upload the approved files to the matching `variations/` folder. The prompt builder is provider-neutral; automated image generation requires a separately configured secure image API/backend.
