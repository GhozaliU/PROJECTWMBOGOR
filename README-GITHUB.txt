WM CENTER BOGOR - DEPLOYMENT

1. Replace index.html in your existing GitHub repository with this index.html.
2. Add the assets folder from this package to the repository (including assets/photos.json).
3. Ensure GitHub Pages is enabled for the intended branch (usually main / root).
4. Open the deployed site and click a property marker.
5. In the photo section, enter:
   - GitHub owner (username or organization)
   - Repository name
   - Branch (usually main)
   - Fine-grained Personal Access Token
6. Select JPG, PNG, or WebP photos (maximum 10 MB each), then click Upload foto terpilih.

TOKEN REQUIREMENTS
Create a fine-grained token restricted to this one repository, with Repository permissions:
Contents: Read and write.
Do not use a classic token with broad account access. The token is entered into the page at runtime and is not saved to localStorage or the HTML. Clear/close the page when finished. Anyone with access to the running browser session could potentially inspect an active token, so use a dedicated, narrowly scoped token and revoke it when no longer needed.

PHOTO STORAGE
Photos are committed to assets/properties/ and indexed in assets/photos.json. The app reads the manifest so the main property detail and list thumbnails can show the images for all site visitors after GitHub Pages redeploys.

All original map data, Leaflet layers, filters, notes, marker colors, and map interactions are retained. Notes and marker color customizations remain browser-local as in the original file; photo files are stored in GitHub.

Folder assets/icons berisi ikon custom untuk padel, tenis, gym, dan gerbang tol. Jangan pisahkan folder ini dari index.html. Basemap tersedia hanya Esri Street dan Esri Satellite.
