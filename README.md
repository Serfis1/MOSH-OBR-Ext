# Character Sheets (Owlbear Rodeo extension) - v0.1

Imports `character-v1` JSON files from the Mothership character creator, shows the sheet, and rolls stat checks, saves, panic checks and weapon damage (Mothership 1e rules).

## Publish on GitHub Pages
1. Create a GitHub repo and upload these four files (`manifest.json`, `icon.svg`, `index.html`, `README.md`) to the repo root.
2. Repo Settings > Pages > Deploy from branch `main`, folder `/ (root)`.
3. Your manifest URL will be `https://<your-user>.github.io/<repo>/manifest.json`.

## Install in Owlbear Rodeo
Profile menu > Extensions > Add extension > paste the manifest URL.

## Notes
- Opened directly in a browser it runs in standalone mode (localStorage) for testing.
- Characters are stored in room metadata (16 kB total limit), without the backstory.
- The SDK loads from jsDelivr (`@3`). Pin an exact version once you know which you tested.
