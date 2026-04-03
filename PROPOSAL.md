# Proposal: Map Search Service

## Summary

Map Search is a new installable service for Project Nomad that adds full-text search for place names, street names, and points of interest across downloaded map packages. It works entirely offline using the existing PMTiles data — no external geocoding APIs required.

## Problem

Project Nomad provides excellent offline map viewing with downloadable regional PMTiles packages. However, there is currently no way to search for a specific place, street, or point of interest on the map. Users must manually pan and zoom to find locations.

## Solution

Map Search extracts named features from the vector tile data already present in downloaded PMTiles files and builds a searchable SQLite FTS5 index. It provides:

- A search UI with an integrated MapLibre GL map viewer
- Full-text search with prefix matching across places, roads, POIs, water bodies, and landforms
- Per-file incremental indexing that tracks which map packages have been indexed
- Background indexing with live progress, so the UI remains responsive during long operations
- Sync/rebuild/cancel controls so users can manage the index after downloading new map regions

## Technical Details

- **Language:** Python 3.12 (FastAPI + uvicorn)
- **Search engine:** SQLite FTS5 (zero external dependencies)
- **Tile parsing:** Custom PMTiles v3 reader and MVT protobuf decoder (no heavy geo libraries)
- **Container image:** ~60 MB (python:3.12-slim + fastapi + uvicorn)
- **Runtime memory:** ~30-50 MB typical

### Storage Requirements

| Scope | Index Size | Features | Index Time |
|-------|-----------|----------|------------|
| 1 state | ~100 MB | ~430,000 | ~2 min |
| All 50 US states | ~2.5 GB | ~15,800,000 | ~45-60 min |

The index is stored separately from map data and can be deleted and rebuilt at any time.

### Integration Points

- **Reads from:** `/opt/project-nomad/storage/maps/pmtiles/` (read-only mount)
- **Writes to:** Its own storage directory for the SQLite index
- **Network:** Connects to `nomad_admin` on the Project Nomad Docker network to proxy map tile rendering (avoids CORS issues)
- **Port:** 8400 (configurable)
- **Dependencies:** None (does not depend on any other installable service)

### Container Config

```javascript
{
    service_name: 'nomad_map_search',
    friendly_name: 'Map Search',
    powered_by: null,
    display_order: 5,
    description: 'Search for places, streets, and points of interest in your downloaded maps',
    icon: 'IconMapSearch',
    container_image: 'ghcr.io/crosstalk-solutions/project-nomad-map-search:latest',
    container_config: {
        HostConfig: {
            RestartPolicy: { Name: 'unless-stopped' },
            Binds: [
                '/opt/project-nomad/storage/maps/pmtiles:/data/pmtiles:ro',
                '/opt/project-nomad/storage/map-search:/data/index',
            ],
            PortBindings: { '8080/tcp': [{ HostPort: '8400' }] },
        },
        ExposedPorts: { '8080/tcp': {} },
        Env: [
            'PMTILES_DIR=/data/pmtiles',
            'INDEX_DIR=/data/index',
            'NOMAD_HOST=nomad_admin:8080',
        ],
    },
    ui_location: '8400',
    is_dependency_service: false,
    depends_on: null,
}
```

## Alignment with Project Goals

- **Offline-first:** Works entirely offline using existing map data, no internet required
- **Privacy-focused:** No external API calls, all processing happens locally
- **Educational value:** Helps users explore and learn about geography in their downloaded map regions
- **Lightweight:** Minimal container with only two Python dependencies (fastapi, uvicorn)
- **Non-destructive:** Mounts PMTiles directory read-only, stores index separately

## Files

| File | Purpose |
|------|---------|
| `indexer.py` | PMTiles reader, MVT decoder, feature extraction, SQLite indexing |
| `server.py` | FastAPI application with search API, index management, map proxy, and UI |
| `Dockerfile` | Container build (python:3.12-slim based) |
| `requirements.txt` | Python dependencies (fastapi, uvicorn) |

## Screenshots

*[To be added — search UI with map, indexing progress, results panel]*
