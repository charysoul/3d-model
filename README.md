# 3D Site Tour

A 3D viewer for the project that runs on GitHub Pages. It loads `model.glb` from this folder, shows reference images in a pop-up gallery, and can put image pins and plot labels on the model.

## Files

| File | What it is |
|---|---|
| `index.html` | The viewer. You don't need to edit it. |
| `config.json` | Project name, model file name, image list, labels. **Edit this one.** |
| `images/` | Your reference images. |
| `model.glb` | **Add this yourself**: your SketchUp export. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. Keep it. |

## 1. Add the model

1. In SketchUp, go to File > Export > 3D Model and choose **glTF Binary (*.glb)**.
2. Compress it (strongly recommended): open **gltf.report** in a browser and drop the .glb on it. In the Script tab, resize textures to 1024 px and apply Meshopt or Draco, then export. The viewer reads both compression types.
3. Rename the result to `model.glb` and put it in this folder.

Size limits: GitHub rejects files over **100 MB**. Aim for **under 60 MB** so the model opens smoothly on phones.

## 2. Add reference images

1. Resize each image to about 1600 px wide and save as JPG.
2. Put them in `images/`. Use simple names with no spaces, like `club-house.jpg`.
3. List them in `config.json`:

```json
"images": [
  { "file": "images/aerial-view.jpg", "title": "Aerial view", "caption": "Bird's-eye render" },
  { "file": "images/club-house.jpg",  "title": "Club house",  "caption": "Entrance elevation", "pos": [12.4, 9.1, -30.2] }
]
```

All images appear in the **Gallery** pop-up. An image with a `"pos"` also shows as a round pin on the model. Tapping the pin opens the image, and **Show on model** flies the camera to it.

## 3. Find positions for pins and plot labels

1. Open the site with `?edit` at the end of the link, for example `https://yourname.github.io/repo-name/?edit`.
2. Tap a spot on the model. The box at the top shows its position, like `[12.40, 9.10, -30.20]`.
3. Copy that into `"pos"` for an image, or into `labels` for a plot number:

```json
"labels": [
  { "text": "Plot 27", "pos": [12.4, 9.1, -30.2] },
  { "text": "Club house", "pos": [-40.0, 12.0, 5.5] }
]
```

Positions stay correct if you export the model again from the same SketchUp file.

## 4. Put it online with GitHub Desktop

1. File > New repository, then name it (for example `ghr-callisto-3d`).
2. Copy all these files, plus your `model.glb`, into the repository folder.
3. Commit to main, then click **Publish repository** and untick "Keep this code private".
4. On github.com, open the repository and go to Settings > Pages. Set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

After any change (new images, labels, a new model), commit and push again in GitHub Desktop. The site updates in a minute or two. If the old version still shows, refresh the browser.

## Viewer controls

- Drag to orbit, pinch or scroll to zoom, and right-drag or two-finger drag to pan.
- **Overview / Front / Side / Top / Street** are camera presets.
- **Auto-rotate**, **Night** and **Pins** (show or hide pins and labels).
- **Open file** previews any .glb from your device without uploading it.

## Testing on your computer

Opening `index.html` by double-clicking won't load the model, because browsers block that. Either push to GitHub and use the Pages link, or run `python -m http.server` in this folder and open `http://localhost:8000`.

## Location and 360° views

In `config.json`:

```json
"location": {
  "name": "GHR Callisto",
  "address": "Village, Taluka, State",
  "mapsUrl": "https://maps.app.goo.gl/...",
  "lat": 15.4000,
  "lng": 73.9000
},
"views360": [
  { "title": "Entrance gate", "image": "images/360-gate.jpg" },
  { "title": "Club house", "url": "https://360eye.in/..." }
]
```

- With `lat` and `lng` set, the Location panel shows an embedded map. Without them it shows only the Google Maps buttons.
- `"image"` is an equirectangular (2:1) panorama stored in `images/`. It opens in the built-in viewer. Use JPG, about 4096 px wide.
- `"url"` opens an external 360 page in a new tab.

## Surroundings

In `config.json`:

```json
"surroundings": {
  "forest": true,
  "trees": 3500,
  "treeColor": "#3f6d3a",
  "satellite": {
    "image": "images/satellite.jpg",
    "widthM": 600,
    "rotation": 0,
    "offset": [0, 0]
  }
}
```

- `forest` plants a ring of trees around the site. Set it to `false` to remove them. If a satellite image is set, the trees are hidden unless you also set `"forest": true`.
- `satellite` lays a top-down photo of the area under the model. `widthM` is the real width of the photo in metres, `rotation` turns it in degrees, and `offset` moves it `[east, south]` in metres. Change these until the roads and plot edges line up with the model.
