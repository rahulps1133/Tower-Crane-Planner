# TOWER CRANE PLANNER
Tower Crane Planner for site logistics. Developed by Ar Design Atelier.

Static web app (no build step, no API key). Files:
- index.html  (the whole app)
- logo.jpg    (Ar Design Atelier logo)

## Deploy: GitHub then Vercel
1. Create an account at github.com and vercel.com (sign up to Vercel with GitHub).
2. On GitHub: New repository, name it tower-crane-planner, keep it Public or Private, Create.
3. Click "uploading an existing file", drag in index.html and logo.jpg, Commit changes.
4. On Vercel: Add New, Project, Import the tower-crane-planner repository.
5. Framework Preset: Other. Leave Build Command, Output Directory and Install Command empty. Click Deploy.
6. Open the link Vercel gives you (https://tower-crane-planner.vercel.app or similar).
7. To update: edit or re-upload index.html on GitHub, Commit. Vercel redeploys within a minute.
8. Optional: Vercel project, Settings, Domains, to add your own domain.
No environment variables are needed. Do not put any API key in the files.

## Testing OpenStreetMap, IFC and GLB loading
These load libraries and data from the internet, so test on the Vercel link (or locally with:
python3 -m http.server, then open http://localhost:8000). They do not work inside Claude's preview.

## Realistic surroundings (free options)
- Map data (OSM): enter latitude and longitude, click Load map data. Buildings, roads, parks and water appear, with traffic.
- Satellite background: click Satellite background + buildings. Uses Esri World Imagery tiles (credit required, light use).
- Your own Blender scene: export GLB (File, Export, glTF 2.0), load it under 3D model import and tick Use as surrounding.
- IFC or GLB building: load it under 3D model import to include it in the reach check.
