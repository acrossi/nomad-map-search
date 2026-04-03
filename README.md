# Map Search

A search service for Project Nomad that indexes place names, street names, and points of interest from downloaded PMTiles map packages. Provides full-text search with an interactive map viewer.

## What It Does

Map Search reads the vector tile data inside your existing PMTiles map files, extracts all named features (places, roads, POIs, water bodies, landforms), and builds a searchable index. Users can search for any location by name and see results on a map.

**Searchable layers:**
- **Places** — cities, towns, neighborhoods, counties
- **Roads** — streets, highways, routes
- **POIs** — airports, parks, schools, hospitals
- **Water** — rivers, lakes, bays, streams
- **Earth** — mountains, islands, peninsulas

## Features

- Full-text search with prefix matching (type "Rich" to find "Richmond")
- Interactive MapLibre GL map with fly-to navigation
- Per-file incremental indexing — only processes new or changed map packages
- Background indexing with live progress tracking
- Sync, rebuild, and cancel controls in the UI
- Results ranked by type (places first) and population
- Proxies map tiles from Project Nomad (no CORS configuration needed)

## Architecture

Map Search runs as a standalone Docker container alongside the Project Nomad stack:

- **Python/FastAPI** backend with background indexing thread
- **SQLite FTS5** for full-text search (no additional database dependencies)
- **Custom PMTiles reader + MVT decoder** (no heavy geo dependencies)
- Mounts the existing PMTiles directory read-only
- Connects to the Project Nomad Docker network to proxy map tiles

## Storage Requirements

The search index size scales with the number and size of map packages indexed:

| Scope | PMTiles Size | Index Size | Features |
|-------|-------------|------------|----------|
| 1 state (Virginia) | 446 MB | ~100 MB | ~430,000 |
| 10 states | ~3 GB | ~500 MB | ~3,000,000 |
| All 50 US states | 16 GB | ~2.5 GB | ~15,800,000 |

The index is stored in a Docker volume (`map-search-index`). Indexing all 50 US states takes approximately 45-60 minutes on modest hardware. The index can be deleted and rebuilt at any time from the UI.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Search UI with map viewer |
| `GET` | `/api/search?q=Richmond&limit=20&layer=places` | Search features |
| `GET` | `/api/index/status` | Indexing status, file counts, progress |
| `POST` | `/api/index/sync` | Index new/changed map packages |
| `POST` | `/api/index/rebuild` | Delete index and rebuild from scratch |
| `POST` | `/api/index/cancel` | Cancel running indexing operation |
| `GET` | `/health` | Health check |

## Running Standalone (Development)

```yaml
# docker-compose.yml
services:
  map-search:
    build: .
    container_name: nomad_map_search
    restart: unless-stopped
    ports:
      - "8400:8080"
    volumes:
      - /opt/project-nomad/storage/maps/pmtiles:/data/pmtiles:ro
      - map-search-index:/data/index
    environment:
      - PMTILES_DIR=/data/pmtiles
      - INDEX_DIR=/data/index
      - NOMAD_HOST=nomad_admin:8080
    networks:
      - default
      - nomad_net

volumes:
  map-search-index:

networks:
  nomad_net:
    external: true
    name: project-nomad_default
```

```bash
docker compose build
docker compose up -d
```

Then open `http://localhost:8400` and click **Sync** to begin indexing your map packages.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PMTILES_DIR` | `/data/pmtiles` | Path to directory containing `.pmtiles` files |
| `INDEX_DIR` | `/data/index` | Path to store the SQLite search index |
| `NOMAD_HOST` | `localhost:8080` | Hostname of the Project Nomad admin container |

## Project Nomad Integration

To integrate as a Project Nomad installable service, add the following:

**Service name constant:**
```javascript
MAP_SEARCH: 'nomad_map_search'
```

**Service seeder entry:**
```javascript
{
    service_name: SERVICE_NAMES.MAP_SEARCH,
    friendly_name: 'Map Search',
    powered_by: null,
    display_order: 5,
    description: 'Search for places, streets, and points of interest in your downloaded maps',
    icon: 'IconMapSearch',
    container_image: 'ghcr.io/crosstalk-solutions/project-nomad-map-search:latest',
    source_repo: 'https://github.com/Crosstalk-Solutions/project-nomad-map-search',
    container_command: null,
    container_config: JSON.stringify({
        HostConfig: {
            RestartPolicy: { Name: 'unless-stopped' },
            Binds: [
                `${ServiceSeeder.NOMAD_STORAGE_ABS_PATH}/maps/pmtiles:/data/pmtiles:ro`,
                `${ServiceSeeder.NOMAD_STORAGE_ABS_PATH}/map-search:/data/index`,
            ],
            PortBindings: { '8080/tcp': [{ HostPort: '8400' }] },
        },
        ExposedPorts: { '8080/tcp': {} },
        Env: [
            'PMTILES_DIR=/data/pmtiles',
            'INDEX_DIR=/data/index',
            'NOMAD_HOST=nomad_admin:8080',
        ],
    }),
    ui_location: '8400',
    installed: false,
    installation_status: 'idle',
    is_dependency_service: false,
    depends_on: null,
}
```

## How Indexing Works

1. Reads PMTiles v3 files (Hilbert-curve tile ID encoding)
2. Decodes Mapbox Vector Tile (MVT) protobuf from zoom levels 10-14
3. Extracts features with `name` properties from searchable layers
4. Computes approximate lat/lng coordinates from tile geometry
5. Deduplicates features within each file (by name, layer, kind, and rounded coordinates)
6. Builds SQLite FTS5 full-text search index

The indexer tracks each file by name, size, and modification time. On sync, it compares the PMTiles directory against the index and only processes new or changed files.

## License

Apache License 2.0
