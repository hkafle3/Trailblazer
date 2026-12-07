# Trailblazer

Live site: https://trailblazer.nasaspaceapp.workers.dev

![Trailblazer Explore: the whole SPHEREx sky as a flat map with comets, deep fields and a timeline](docs/explore.jpg)

Trailblazer is a public web tool for NASA Space Apps 2026 Hackathon (challenge: "Planet X and SPHEREx"). It lets anyone explore real infrared photos from NASA's SPHEREx telescope, find the dots that move between photos (comets, asteroids, nearby cold stars).

In order to polish some of the features for public use without altering the submission for the Hackathon, changes are made on this forked repository instead. The readme is also simplified to help user setup their own local instance. Please refer back to the original repository readme for full project details and descriptions.

Original Repository: https://github.com/hkafle3/Trailblazer


## Run it

Needs Node 20 or newer.

```bash
npm install
npm run dev
```

`npm run dev` applies the database migrations to a local D1 database and starts one Cloudflare Worker that serves both the site (`web/`) and the API (`/api/*`). Once the migration is complete, the web app will be available at http://localhost:8787.

## OpenSpace Intergration 

When a patch of sky is selected and is being viewed, the sky image can be exported and viewed in OpenSpace.

### Setup

1. Ensure that v0.22.1 of OpenSpace is installed from https://www.openspaceproject.com/install/download.html or other official sources. 

2. Copy the file `openspace/spherex.asset` into your OpenSpace folder at `data/assets/spherex` and `openspace/spherex.profile` into  `data/profiles`

3. Launch the SphereX profile within the OpenSpace Launcher (`bin/OpenSpace.exe`) with a local instance of Trailblazer running on port 8787.

4. Select a patch of sky in Trailblazer and view the image in OpenSpace projected by the SphereX telescope by clicking on the "Show in OpenSpace" button on the viewing page.

### OpenSpace Features



## How it is built

- **Front end:** plain HTML, CSS and JavaScript in `web/`, no build step. three.js (loaded from a CDN) draws the 3D sky and the intro film. The time-lapse pipeline (`web/live/`) reads SPHEREx FITS images in the browser (including Rice decompression) in a Web Worker, so the free Worker tier only has to find the images.
- **Back end:** one Cloudflare Worker (`worker/src/`) plus a D1 database (`worker/migrations/`). It finds images with a prebuilt sky index, fetches Gaia stars and SkyBoT objects, serves comets, comments, candidates and the explored-sky counts, and caches answers in D1 so a slow archive does not slow the site. Details are in `docs/api.md`.
- **Data prep and science:** Python scripts in `bake/` build the coverage map, the sky index, the pre-built time-lapses, known-comet tracks and spectra, the 3D intro data, and the cold-mover detector with its own evaluations.

| Folder | What it holds |
|---|---|
| `web/` | The site. Pages: `index.html` (home), `explore.html` (map), `comet.html` (list and detail), `candidates.html`, `forums.html`, `timelapse.html`, `guide.html`. |
| `worker/` | The Worker, its tests, the D1 migrations and the sky-index reader. |
| `bake/` | Python data preparation and science checks. |
| `design/` | Screen designs, mockups, briefs and the demo video. |
| `docs/` | `team.md` (how we work), `api.md`, `architecture.html`, `PLAN-live.md`, `prior-art.md`, `AI_DISCLOSURE.md`. |


## Data credits

- SPHEREx images and sky tiles: NASA/IPAC Infrared Science Archive (IRSA).
- Star positions and motions: ESA Gaia DR3.
- Known comets and asteroids per image: IMCCE SkyBoT.
- Comet paths and predicted brightness: NASA JPL Horizons and the Small-Body Database.
- Galaxy redshifts for the depth data: SIMBAD, operated at CDS, Strasbourg, France (Harvard mirror). Star distances: ESA/Gaia/DPAC. Small-body distances: IMCCE SkyBoT (Berthier et al. 2006).
- Sky labels on the Explore map (`bake/sky_labels.py`, `web/data/labels.json`):
  - Constellation borders: Davenhall, A. C. & Leggett, S. K. 1989, *Catalogue of Constellation Boundary Data*, VizieR VI/49. Which constellation a position is in: Roman, N. G. 1987, PASP 99, 695, VizieR VI/42. This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI 10.26093/cds/vizier).
  - Constellation name positions and ranks: d3-celestial, © 2015 Olaf Frohn, BSD 3-Clause (full text in `web/data/labels-LICENSE.txt`).
  - Object positions: this research has made use of the SIMBAD database, operated at CDS, Strasbourg, France.
  - Star names: the IAU Working Group on Star Names (WGSN), from the IAU Catalog of Star Names (IAU-CSN, E. Mamajek).

## Team and licence

Built by a team of four at the NASA Space Apps Challenge, New York City (NYU Tandon). How we work and who owns what: `docs/team.md`. MIT licence (`LICENSE`).
