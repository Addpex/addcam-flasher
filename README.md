# AddCam Web Flasher V1

This is the first frontend scaffold for the AddCam browser flasher.

## Important

The included `firmware/manifest.json` expects this file:

    firmware/AddCam-V2.0-merged.bin

That firmware file is NOT included yet. The site is therefore not flash-ready until
the real merged AddCam firmware is placed at that path.

## Local preview

You can preview the layout with any local web server.

For actual Web Serial flashing, deploy the site via HTTPS (for example Vercel).

## Structure

- index.html
- style.css
- firmware/manifest.json
- firmware/PUT-MERGED-FIRMWARE-HERE.txt

## Next step

Create/export a merged ESP32-C3 firmware binary from the exact AddCam build and put it at:

    firmware/AddCam-V2.0-merged.bin

Then deploy the folder to an HTTPS host.
