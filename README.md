# Equus — A living portrait

A browser-based Three.js study of a chestnut horse, built from procedural geometry with soft lighting, shadows, and a gently animated idle pose. Drag to orbit around the model and scroll to zoom.

## Run locally

Serve this directory over HTTP (ES modules are not available from `file://`) and open it in a WebGL-enabled browser:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. Three.js is loaded from jsDelivr; an internet connection is required.
