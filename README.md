# TrueWorX (SolidWorks Add-in)
## TrueWorX — automation that just works

This repo hosts **downloads (installer)**, **templates**, and **end-user docs** for the TrueWorX SolidWorks add-in.

Website:
- https://www.freezeants.com/

Source code:
- https://github.com/FreezeAnts/TrueWorX.git

## What it does
- **Create Drawing** (parts): writes custom properties, creates/overwrites a `.SLDDRW` using templates, adds standard views and a flat pattern sheet.
- **Assembly Process** (assemblies): exports sheet metal flat patterns to DXF/DWG and models to STEP into a job folder, and can generate/overwrite missing `.SLDDRW` files next to models (no PDFs).
- **Export PDFs**: exports PDFs from existing `.SLDDRW` files into a `PDF\\` subfolder.
- **Print DWGs**: batch-converts `.SLDDRW` files in a chosen folder to `DWG\\*.DWG`.


## Download & Install
<!-- TWX_LATEST_START -->
Latest release: v1.0.34 (2026-12-29)
Download: https://www.freezeants.com/
Direct download (latest): https://github.com/FreezeAnts/TrueWorX-Releases/raw/main/installer/TrueWorXSetup_Latest.exe
<!-- TWX_LATEST_END -->

1) Download the installer from `installer/`:
   - `installer\TrueWorXSetup_Latest.exe` (always points at the current version)
   - `installer\TrueWorXSetup_<version>.exe` (current version)
2) Run the installer **as Administrator**.
3) Restart SolidWorks.
4) In SolidWorks: `Tools → Add-Ins` → enable **TrueWorX**.

To unregister: run `C:\TrueWorX\Release\unregister.bat` as Administrator.

## How To’s
- Install, licensing, templates, troubleshooting, and the install video: `How To's\README.md`
- Settings location + samples: `Settings\README.md`

## Updates
- Install the new version by running the newer installer (same steps as install).
- Settings are stored in `%APPDATA%\\TrueWorX\\settings.json` and typically survive updates.

## Templates
- `templates/` contains downloadable templates used by the add-in (example: `templates\\CutlistTemplate.xlsx`).
- In SolidWorks, open the TrueWorX settings dialog and point the template paths at the files you want to use.

## Licensing
- TrueWorX includes a **30-day trial** that starts automatically on first run (no key needed).
- Paid licenses use a license key entered in the TrueWorX license dialog.
- If SolidWorks cannot access the internet, ask for an **offline activation token** (used with the machine id shown in the license dialog).

## Notes
- **Assembly Process** runs in the background so SolidWorks stays usable while processing.







