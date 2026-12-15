# Sanatan Hosting Game Panel

Official documentation repository for the **Sanatan Hosting** (`sanatanhost.in`) game server management panel powered by Pterodactyl.

## CurseForge API Integration Overview
- **Platform:** Pterodactyl Game Server Panel (`sanatanhost.in`)
- **Required Endpoint:** `GET /v1/mods/search` (CurseForge Core API)
- **Purpose:** Enables server owners hosted on Sanatan Hosting to browse and install Minecraft mods, modpacks, and worlds directly onto their private server containers via a one-click installer.

## Licensing & Compliance
- **File Handling & Terms:** All mod and modpack archives are fetched directly from CurseForge's official CDN into the user's active game server container on demand. No CurseForge files are cached, mirrored, or redistributed externally.
