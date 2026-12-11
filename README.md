# iPad 3D Modeler — Stage 1

A browser-based, iPad-oriented 3D modeling foundation inspired by the SketchUp interface shown in the reference screenshot.

## Run it

This app uses Three.js ES modules loaded from jsDelivr. Because browsers restrict ES modules opened directly from `file://`, serve this folder over HTTP/HTTPS:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` on the same device, or deploy the folder to a static HTTPS host (for iPad Safari use a public HTTPS URL).

## Implemented in Stage 1

- SketchUp-inspired top bar, left modeling toolbar, right-side property trays, bottom measurement/status bar.
- 3D viewport with orbit, pan, pinch zoom via Three.js OrbitControls.
- Rectangle-based solid creation, line, circle, selection, erase, move, rotate, scale, paint, tape measure, push/pull-style extrusion.
- Exact numeric extrusion entry, unit selector, precision selector.
- Material color and opacity, display presets (shaded, hidden-line-like edges, wireframe, x-ray, monochrome), grid/axes/background/shadow controls.
- Perspective/parallel camera, standard views, zoom extents, saved camera scenes.
- Editable JSON project save and reopen (`.model3d.json`).
- GLB, OBJ and STL export.
- Touch/Pencil-friendly sizing and responsive iPad layout.

## Known limitations / next stages

- This is the first working foundation, not a complete SketchUp replacement. Arc, polygon, offset, follow-me, true solid boolean operations, robust face-level selection, inference snapping, component browser, tags, section planes and dimension annotations are planned for later stages.
- Native SKP export is not implemented. SKP is a proprietary SketchUp format; use a validated SketchUp import/export bridge or exchange format workflow rather than renaming a GLB/OBJ file to `.skp`.
- DXF export and import of external GLB/OBJ/STL models are planned for subsequent stages.
- For production use, pin dependencies, add offline/PWA support, autosave, robust undo/redo, geometry validation and device testing.
