<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=2200&pause=500&color=00FF88&center=true&vCenter=true&width=950&height=65&lines=3D+PRINT+%2F%2FSTL+MANAGER;PREVIEW+%2F%2FMESH+CHECK;ORIENT+%2F%2F+HANDOFF" alt="3d print model stl">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=17&duration=1800&pause=400&color=00D9FF&center=true&vCenter=true&width=800&lines=%3E+READING+MESH...;%3E+HOLES+FOUND+2;%3E+OVERHANG+SHADED;%3E+REPORT+READY" alt="System status">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">
    <img src="https://img.shields.io/badge/DOWNLOAD-3CB043?style=for-the-badge&logo=github&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:7C4DFF&height=3&section=header" width="100%">
</p>

<h2 align="center">✦ print the model // not the mistake ✦</h2>

<p align="center">
  a free windows manager for print files. see the shape, read the mesh faults, shade the overhangs, scale it honestly — and only then open a slicer.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:7C4DFF,50:FF00D4,100:00FF88&height=3&section=header" width="100%">
</p>

two hours into a print is a bad time to learn that the model had a hole in one wall. the manager looks at the file first: preview with a real shading mode, a mesh report listing non-manifold edges, holes and shells, and a thin-wall check that names the thickness against the nozzle you print with.

orientation is a decision, not a default. the model can be dropped onto a bed plane, turned per axis, and shaded by overhang angle, so the supports needed are visible before a slicer decides for you. scale is shown in millimetres with the volume and filament estimate attached, so a resized model is not a surprise cost.

the handoff is deliberate: a saved profile carries the printer and material, and the file leaves the manager as stl or 3mf into the slicer you configured. one free build, windows 10 or 11, run as administrator.

<details>
<summary>📑 Contents</summary>

1. [Preview](#-preview)
2. [Mesh Check](#-mesh-check)
3. [Orient and Handoff](#-orient-and-handoff)
4. [Module Overview](#-module-overview)
5. [Why Use It](#-why-use-it)
6. [About STL](#-about-stl)
7. [FAQ](#-faq)

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,100:00D9FF&height=3&section=header" width="100%">
</p>

## ⚡ KEY FEATURES

### <img src="https://img.shields.io/badge/01-PREVIEW-00C853?style=for-the-badge"> PREVIEW

- 🧊 **real shading** — the model drawn with a lighting model that reveals dents and flat faces instead of a solid silhouette.
- 📐 **measure** — point to point distance, wall thickness and a bounding box in millimetres.
- 🎞️ **turntable** — a slow rotation view for checking a shape from every side.
- 📦 **multi-file** — several stl or 3mf files opened at once, each in its own tab.

### <img src="https://img.shields.io/badge/02-MESH_CHECK-00B8D4?style=for-the-badge"> MESH CHECK

- 🕳️ **holes and shells** — open boundaries and detached shells counted and marked on the surface.
- 🧱 **non-manifold edges** — edges shared by more than two faces highlighted where a slicer would guess.
- 📏 **thin walls** — the thinnest parts compared with the nozzle diameter set in the profile.
- 🧾 **text report** — every fault listed with a count, exportable for notes.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C4DFF,100:FF00D4&height=3&section=header" width="100%">
</p>

### <img src="https://img.shields.io/badge/03-ORIENT_%26_HANDOFF-7C4DFF?style=for-the-badge"> ORIENT AND HANDOFF

