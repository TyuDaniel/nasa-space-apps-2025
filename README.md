# Colossal Captures

A tile-based viewer for very large Mars images: the mosaic is cut into small tiles, and the browser only fetches the tiles around what you're looking at, with blurred low-res previews filling the edges while you pan.

[![NASA Space Apps 2025](https://img.shields.io/badge/NASA%20Space%20Apps%202025-3rd%20place%2C%20Athlone-0B3D91)](https://www.spaceappschallenge.org/)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React%2019-TypeScript-61DAFB?logo=react&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-tile%20store-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Azure-2496ED?logo=docker&logoColor=white)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)

> **3rd place at the NASA Space Apps Challenge 2025 Athlone local event**, built by team **Debugonauts**.

> **Note:** Portions of this codebase and debugging were developed with assistance from AI tools.

## Context

We built this for the [NASA Space Apps Challenge](https://www.spaceappschallenge.org/) 2025 as team Debugonauts, and placed 3rd at the Athlone local event. The problem we picked was how to explore an image that is far too big to load in one go. Our answer was to treat it like a map: split it into a grid of 128 x 128 px tiles, store them in a database, and let the browser fetch only the part you are looking at.

The dataset is NASA's Viking colour mosaic of Mars. The tile database committed in this repo holds a 64 x 128 grid of tiles (a 16,384 x 8,192 px image), along with a preview version of every tile.

This repository is my fork of the team repo, [MarkIsMyNames/SpaceApps-2025](https://github.com/MarkIsMyNames/SpaceApps-2025), kept so the project shows up on my profile. The full commit history is preserved.

## Features

- **Viewport-driven loading.** Only tiles that intersect the 1024 x 512 viewport are fetched at full quality. Tiles within a 768 px border around it get a low-res preview, and tiles more than 3096 px away are dropped from memory.
- **Progressive rendering.** Previews are drawn underneath with a slight blur; full-quality tiles fade in on top, so you rarely see empty space while panning.
- **Centre-out ordering.** Tiles are sorted by distance from the viewport centre and requested in batches of 12, with a 100 ms debounce while you pan.
- **Panning.** Drag with mouse or touch, or use `W` `A` `S` `D` (50 px per key press).
- **SQLite tile store.** Tiles are stored as BLOBs in `backend/tiles.db`, indexed by row and column, with WAL mode, a memory-mapped read path and a small connection pool.
- **Server-side caching.** An in-memory LRU cache holds the 200 most recently served tiles, and the metadata response is cached after the first request.
- **Live ingestion.** A `watchdog` file watcher picks up new or modified tiles in `backend/images/` and `backend/image_previews/` and writes them into the database while the server is running.
- **Reproducible data pipeline.** Scripts download the mosaic from NASA Trek's WMTS service, stitch it into one image and cut it into tiles.
- **Containerised.** Dockerfiles for both services, a Compose file, and scripts and docs for deploying to Azure.

## How it works

```mermaid
flowchart LR
    A["NASA Trek WMTS<br/>Mars Viking MDIM21 mosaic"] -->|generate_image.py<br/>download + stitch, zoom 5| B["mars_viking_z5.jpg"]
    B -->|split_image.py| C["images/ (128 px tiles)<br/>image_previews/ (previews)"]
    C -->|first start + file watcher| D[("tiles.db<br/>SQLite BLOBs")]
    D --> E["Flask API<br/>LRU cache + connection pool"]
    E -->|/api/tiles/...| F["React TileViewer<br/>viewport zones"]
```

**Data pipeline (offline).** `backend/scripts/generate_image.py` reads the WMTS capabilities document, downloads every tile for the chosen zoom level concurrently (with retries), and stitches them into a single image. `backend/scripts/split_image.py` cuts that image into a grid of 128 px JPEG tiles named `r###_c###.jpg`, plus a lower-quality preview of each tile (`r###_c###_preview.jpg`). `split_image_improved.py` is an alternative that writes half-resolution previews instead.

**Backend.** When `app.py` starts it creates the SQLite schema and, if the database hasn't been populated yet, scans `images/` and `image_previews/` and loads every tile into it. After that, tiles are always served from the database: an LRU cache is checked first, then the database. The file watcher keeps the database in sync with the tile folders while the server is running.

**Frontend.** `TileViewer.tsx` fetches `/api/tiles/meta` to learn the grid size and tile dimensions, centres the view, and then recalculates the set of needed tiles on every (debounced) pan. Each tile is preloaded with an `Image` object before being added to the render map, so tiles appear whole rather than streaming in.

### API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/tiles/meta` | Grid bounds, centre, tile and preview sizes, file extensions |
| `GET` | `/api/tiles/<row>/<col>` | Full-quality tile |
| `GET` | `/api/tiles/preview/<row>/<col>` | Preview tile |
| `GET` | `/api/images` | Lists files in `backend/images/` |
| `GET` | `/images/<filename>` | Serves a file from `backend/images/` |
| `POST` | `/api/view-data` | Appends a view-state record to `view_data.json` (not called by the current frontend) |

## Data source

| Dataset | Provider | Access |
|---------|----------|--------|
| **Mars Viking MDIM21 Color Mosaic Global 232m** (`Mars_Viking_MDIM21_ClrMosaic_global_232m`) | NASA Solar System Treks Project (SSTP), Jet Propulsion Laboratory (JPL), California Institute of Technology | [NASA Trek WMTS API](https://trek.nasa.gov/tiles/apidoc/trekAPI.html?body=mars). Global colour mosaic of Mars built from Viking Orbiter imagery, downloaded at zoom level 5. Accessed October 2025. |

## Tech stack

| Layer | Tools |
|-------|-------|
| Backend | Python, Flask, flask-cors, Pillow, watchdog, SQLite |
| Data pipeline | requests, Pillow, tqdm |
| Frontend | React 19, TypeScript 5.9, Vite 7, Axios, ESLint |
| Deployment | Docker, Docker Compose, nginx, Azure Container Registry, Azure Container Instances / Container Apps |

## Getting started

### Prerequisites

- **Python 3.9+** (the Docker image uses 3.9)
- **Node.js 20.19+ or 22.12+** (required by Vite 7) and npm
- Optional: **Docker** with Compose, and the **Azure CLI** for deployment

> **macOS:** the backend listens on port 5000, which AirPlay Receiver also uses. Turn off AirPlay Receiver in System Settings, or the backend will fail with "Address already in use".

### Run locally with the included tile database

`backend/tiles.db` already contains the full tile set, so you can run the viewer without downloading anything from NASA.

```bash
git clone https://github.com/TyuDaniel/nasa-space-apps-2025.git
cd nasa-space-apps-2025

# Backend (terminal 1)
cd backend
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install Flask flask-cors Pillow watchdog
python app.py                     # http://localhost:5000
```

```bash
# Frontend (terminal 2)
cd frontend
npm install
npm run dev                       # http://localhost:5173
```

Open http://localhost:5173. The Vite dev server proxies `/api` and `/images` to the backend on port 5000.

`start-local.sh` starts both servers from one terminal. Activate the backend virtual environment first, since the script runs `python app.py` directly. Its health check probes port 3000, so it may say the frontend "might not be ready yet"; the app is still served at http://localhost:5173.

### Regenerate the tiles from NASA Trek

`setup.sh` does this in one go: it creates `backend/venv`, installs the dependencies, downloads the mosaic and splits it into tiles. It was written for Git Bash on Windows (it upgrades pip via `python.exe`), so on macOS or Linux run the same steps by hand:

```bash
cd backend
mkdir -p images image_previews
python3 -m venv venv && source venv/bin/activate
pip install requests pillow tqdm Flask flask-cors watchdog

cd scripts
python generate_image.py \
  --capabilities "https://trek.nasa.gov/tiles/Mars/EQ/Mars_Viking_MDIM21_ClrMosaic_global_232m/1.0.0/WMTSCapabilities.xml" \
  --layer Mars_Viking_MDIM21_ClrMosaic_global_232m \
  --zoom 5 \
  --out mars_viking_z5.jpg
python split_image.py             # writes ../images and ../image_previews
```

`app.py` only scans the tile folders when the database hasn't been populated yet. To rebuild `tiles.db` from freshly generated tiles, move the existing `backend/tiles.db` aside before starting the backend. The downloaded mosaic and the tile folders are git-ignored.

### Docker

```bash
docker compose up --build
```

- Frontend (nginx): http://localhost
- Backend API: http://localhost:5000/api/tiles/meta

nginx serves the built frontend and proxies `/api/` and `/images/` to the backend container. `start-local.ps1` does the same build-and-start on Windows. More detail, including troubleshooting and volume mounts, is in [docs/DOCKER.md](docs/DOCKER.md).

Two things in the Docker setup need a fix before it will build and run cleanly:

- `backend/requirements.txt` does not list `watchdog`, which `app.py` imports, so add it there.
- `frontend/Dockerfile` builds on `node:18-alpine`, but Vite 7 needs Node 20.19+, so use `node:20-alpine` or `node:22-alpine`.

### Deploying to Azure

`deploy-azure.sh` logs in with the Azure CLI, creates a resource group and an Azure Container Registry, and builds both images in the registry with `az acr build`. The resource group, region and registry name can be overridden with the `RESOURCE_GROUP`, `LOCATION` and `ACR_NAME` environment variables.

```bash
ACR_NAME=<unique-registry-name> ./deploy-azure.sh
```

[DEPLOYMENT.md](DEPLOYMENT.md) covers the rest: uploading tile data to an Azure File Share, running the containers on Azure Container Instances or Azure Container Apps, logs, updates and clean-up.

## Project structure

```
.
├── backend/
│   ├── app.py                   # Flask API, SQLite tile store, LRU cache, file watcher
│   ├── tiles.db                 # Pre-built tile database (full and preview tiles)
│   ├── requirements.txt         # Python dependencies used by the Docker image
│   ├── Dockerfile
│   ├── view_data.json           # Output of POST /api/view-data
│   └── scripts/
│       ├── generate_image.py    # WMTS download and stitch (NASA Trek)
│       ├── split_image.py       # Cut the mosaic into tiles and previews
│       └── split_image_improved.py  # Variant with half-resolution previews
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   └── components/          # TileViewer, HighResTile, PreviewTile, Header, Logo, Title
│   ├── nginx.conf               # Static hosting and API proxy for the Docker image
│   ├── Dockerfile               # Multi-stage build: Node, then nginx
│   └── vite.config.ts           # Dev-server proxy to the backend
├── extra/wmts_stitch.py         # Original stand-alone version of the WMTS stitcher
├── docs/
│   ├── DOCKER.md                # Docker usage, troubleshooting, CI example
│   └── IMPLEMENTATION_SUMMARY.md  # Notes on the dynamic loading design
├── docker-compose.yml
├── docker-compose.azure.yml     # Overrides for pushing images to a registry
├── deploy-azure.sh
├── DEPLOYMENT.md                # Azure deployment guide
├── setup.sh                     # Download and tile the mosaic (Git Bash on Windows)
├── start-local.sh / start-local.ps1
└── LICENSE
```

## Limitations

- There is no zoom; the viewer pans across a single resolution level.
- The viewport is a fixed 1024 x 512 px.
- The surface selector in the header (Mars / Andromeda) is a placeholder. Only the Mars mosaic is wired up.
- The backend CORS allow-list only includes `localhost:5173` and `localhost:3000`.

## Team

Debugonauts:

- Mark ([@MarkIsMyNames](https://github.com/MarkIsMyNames))
- [@sebbykim](https://github.com/sebbykim)
- Daniel ([@TyuDaniel](https://github.com/TyuDaniel))
- [@Tully9](https://github.com/Tully9)
- [@LizaBr23](https://github.com/LizaBr23)

Fork of the team repository: [MarkIsMyNames/SpaceApps-2025](https://github.com/MarkIsMyNames/SpaceApps-2025).

## Acknowledgements

- Imagery from the NASA Solar System Treks Project (JPL / Caltech): Mars Viking MDIM21 Color Mosaic.
- Thanks to the NASA Space Apps Challenge organisers and the Athlone local event team.

## License

Released under the [GNU General Public License v3.0](LICENSE).
