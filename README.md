# BronchSim — a free virtual bronchoscopy trainer

BronchSim lets learners "drive" a bronchoscope through a real, CT-derived airway to
learn tracheobronchial anatomy — trachea, carina, lobar and segmental bronchi — with
an on-screen joystick, a schematic map, and an on-demand anatomy/quiz mode.

**Live:** https://bronchsimulator.com

It runs as three self-contained static files (no server, no build step):

```
index.html        the application (Three.js via CDN)
airway.data.js    the flight path (centerline) + anatomy labels
airway.model.js   the 3D airway mesh, inlined as base64 glTF
```

Open `index.html` in a modern browser, or host the folder on any static host
(Cloudflare Pages, Netlify, GitHub Pages).

## How it was made
A watertight CT-derived airway surface was centerline-extracted (3D Slicer / VMTK),
processed into a navigable branch tree, and paired with the mesh for a first-person
fly-through. Segmental labels were placed on the mesh sub-branches and reviewed for
anatomical accuracy.

## Citation
If you use BronchSim in teaching or research, please cite it (see `CITATION.cff`).
Once archived on Zenodo, cite the DOI shown on the Zenodo record.

## Authors & acknowledgements
- Created by **Andrea Jonas, MD**, Stanford University School of Medicine.
- Airway model courtesy of **Dr. Henry Guo** and **Chris Le Castillo**.
- Anatomical review by **Dr. Brian Shaller**.

## License
Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see
`LICENSE`. You may share and adapt with attribution. The included airway model is
provided with the permission of its authors; please retain their attribution.

## Disclaimer
For education only — not for clinical use or diagnosis.
