# Zura Paintout has moved into Zura Studio

The standalone contest application is retired. Paintout is now part of **[Zura Nodes / Zura Studio](https://github.com/ZURAVFX/ComfyUI_zura_nodes)**.

## Use Paintout

1. Install or update **Zura Nodes**, published by **ZURAVFX**, in ComfyUI.
2. Open **Zura Studio**.
3. Choose **Video > Paintout / clean plate**.

The main Studio includes tracked and trimmable mask segments, clean-frame painting and imports, stacked paint layers, retry, blend and brightness controls, saved projects, model setup and SDR/HDR processing. It also includes later Studio improvements. See the [current setup guide](https://github.com/ZURAVFX/ComfyUI_zura_nodes/blob/main/INSTALL_STUDIO.md) and [consolidation notes](https://github.com/ZURAVFX/ComfyUI_zura_nodes/blob/main/docs/PAINTOUT_CONSOLIDATION.md).

## Existing installations and projects

Install Zura Nodes before disabling the old standalone pack through Manager. Keep your ComfyUI data folders, source footage, masks and rendered outputs. Keep the same browser profile and ComfyUI address for existing browser drafts. A different ComfyUI base directory may need its project data copied separately.

This repository's current entry point registers no nodes, routes or frontend. This prevents a retired standalone installation from conflicting with the main Studio. Old workflow node IDs remain available from Zura Nodes; old Paintout launch shortcuts there open the integrated workspace.

## Historical contest source

The [last standalone build](https://github.com/ZURAVFX/Zura-Paintout/tree/0c049f12be652b9df06d758a2dc2b7d7d480fcf8) is retained for provenance. The application assets and workflows in this repository are historical material, not a second supported product. Do not use its old installation instructions for a new setup.

Application code retains its [AGPL-3.0 licence](LICENSE). Model weights and third-party projects retain their own terms. No project data or model weights are removed by this retirement.
