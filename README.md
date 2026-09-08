# AddCam Web Flasher V3

Dark AddCam firmware portal with dynamic version theming.

- V2 selection switches the entire UI to orange.
- V1 selection switches the entire UI to blue.
- Version-specific technical information changes with the selection.
- Includes the actual V1 and V2 installation-guide PDFs.
- Includes View Guide and direct PDF download links.
- Firmware installation remains deliberately disabled until final verified binaries are added.

Expected firmware files:
- firmware/AddCam-V1-merged.bin
- firmware/AddCam-V2.0-merged.bin


## V3.1 Motion update

- Added slow animated ambient glow behind the page.
- Glow color follows the selected AddCam generation:
  - V2 = orange
  - V1 = blue
- Added subtle drifting technical grid.
- Added a soft moving glow inside the flasher panel.
- Motion is CSS-only and pauses automatically when the operating system requests reduced motion.
