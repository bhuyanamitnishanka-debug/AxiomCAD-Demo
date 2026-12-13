# AxiomCAD Interactive Demo

Explore the live interactive 3D engineering sandbox:

**[Open the AxiomCAD demo](https://bhuyanamitnishanka-debug.github.io/AxiomCAD-Demo/)**

This public frontend demonstrates illustrative CAD-style models in the browser. It is a standalone demo and does not connect to a production CAD/CAM service.

## Features

- Switch between a planetary gearbox, hydro data center, and 6-DOF robotic arm.
- Orbit and zoom around each model.
- Toggle wireframe and section-cut views, or explode model components.
- Download the displayed geometry as an STL preview.

## Run locally

Serve the repository root with any static web server. For example:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). The demo loads Three.js modules from unpkg, so an internet connection is required.

## Demo limitations

Models and material/mass values are illustrative only. No engineering analysis is performed, the factor of safety is not analyzed, and STL is the only export format provided.
