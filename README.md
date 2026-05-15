# canada-mhews

Geospatial / humanitarian-mapping artifacts published from this repo to GitHub Pages.

**Live:** https://sophiachen-geo.github.io/canada-mhews/

## Layout

```
/
├── README.md
├── index.html             ← landing page listing artifacts
└── mhews-diagram/
    └── index.html         ← Canada MHEWS v4 architecture diagram
```

Each artifact lives in its own subdirectory under the repo root. Adding a new one means adding a new subdirectory plus a link on the landing page.

## Branches

- `main` — publication root, served by Pages. Always deployable.
- One persistent dev branch per artifact (e.g. `mhews-diagram`). Merge to `main` to publish updates.

## Adding a new artifact

```bash
git checkout main
git checkout -b <slug>
mkdir <slug>
# build <slug>/index.html
# add a link to it on the root index.html
git push -u origin <slug>
# open PR → merge to main when ready; Pages updates automatically
```

## GitHub Pages settings

Settings → Pages → Source: **Deploy from a branch** → Branch: **main** → Folder: **/ (root)**.
