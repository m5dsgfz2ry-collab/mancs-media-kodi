# MANCS MEDIA Kodi Repository

Personalised Kodi setup and skin for NVIDIA Shield / Kodi 21.3 Omega.

## Update endpoint

Repository metadata and ZIP files are served by GitHub raw content:
`https://raw.githubusercontent.com/m5dsgfz2ry-collab/mancs-media-kodi/main/`

The intended File Manager source URL, after enabling GitHub Pages from
branch main, folder / (root), is:

`https://m5dsgfz2ry-collab.github.io/mancs-media-kodi/`

The GitHub Pages URL is not working until the repo and Pages deployment
have actually been created. The raw endpoints require a public repository
named `mancs-media-kodi` under `m5dsgfz2ry-collab`, branch `main`.

## Install on Kodi

1. Add the Pages URL in Kodi's File manager (or transfer the repository ZIP).
2. Add-ons > Install from zip file > repository.mancsmedia-1.0.0.zip.
3. Install from repository > MANCS MEDIA Repository > Program add-ons >
   MANCS MEDIA Setup > Install.
4. Run MANCS MEDIA Setup and choose Complete setup, or Build / update skin.
5. Settings > Interface > Skin > MANCS MEDIA.

The setup contains only MANCS MEDIA artwork and local Kodi skin-builder
source. Colossus, The Loop and The Crew are not distributed here and may
require the user's own configured repositories. Native Kodi functionality
remains in the locally modified Estuary skin.

## Publishing and future updates

Upload the contents of this folder (not an outer containing directory) to
the root of the named GitHub repository's main branch. Enable GitHub Pages
in Settings > Pages > Deploy from a branch > main / (root). The raw
repository endpoints remain usable independently of the Pages index
once the public GitHub repository content is available.

To publish an updated setup, increase the add-on version, create its
versioned ZIP under zips/script.mancsmedia.setup/, update the copied
manifest and addons.xml, then recompute addons.xml.md5 and addons.xml.sha256.
Retain the old ZIPs. Source is included in the setup ZIP under its original
licence and in the normal add-on files. The MD5 file is Kodi's repository
change indicator, not security verification.

This repository has been prepared and validated locally; live publishing
and testing on a physical Shield still need completion.
