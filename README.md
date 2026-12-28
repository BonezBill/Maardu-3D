# MAARDU 3D — browser walking prototype

Static mobile-first 3D walking demo for Maardu. Upload `index.html` to the root of a GitHub repository and enable GitHub Pages (`main` / root). Open the resulting HTTPS URL on desktop, iPhone or iPad.

## Data
At runtime the app requests building footprints, roads, mapped forests/green areas and water polygons from OpenStreetMap through the public Overpass API. Building heights use OSM height/levels tags when available, otherwise approximate fallback heights. Attribution: https://www.openstreetmap.org/copyright.

## Controls
Desktop: click scene to capture mouse, WASD/arrows to walk, mouse to look, V to switch camera. Touch: left joystick to walk, right pad to look, camera button to switch perspective.

## Limitations
This is a functional early prototype, not a complete digital twin. Official Estonian LOD2 building models, measured terrain elevation, detailed facades, interiors, building collision and full streaming are not yet integrated. Terrain is currently a flat base plane. The map service requires an internet connection and may rate-limit requests.
