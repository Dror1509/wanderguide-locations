# wanderguide-locations

Location packages (POI metadata + pre-generated TTS audio) consumed by the [WanderGuide iOS app](https://github.com/Dror1509/wanderguide).

## Layout

- `catalog.json` — list of available packages. The app fetches this on startup from `raw.githubusercontent.com/Dror1509/wanderguide-locations/main/catalog.json`.
- Each package is a tagged release (e.g. `seoul-v1`) whose assets are a single `manifest.json` plus per-POI `*.mp3` files.

## Adding or updating a city

This repo holds only the built artifacts. The build pipeline lives in the main app repo (`build-location-package.py`). Workflow:

1. Update POI data + audio in the app repo, then run `python3 build-location-package.py --id <city>`.
2. From `packages/<city>/`, run:
   ```
   gh release create <city>-v<version> --repo Dror1509/wanderguide-locations manifest.json audio/*.mp3
   ```
3. Commit the regenerated `packages/catalog.json` into `main` here.
