# AddCam Web Flasher

Official AddCam website and browser-based firmware installer.

## Firmware

### AddCam DisplayPort
- Target: ESP32-C3
- Image: `firmware/AddCam-DisplayPort-merged.bin`
- Flash offset: `0x0`
- Size: 4194304 bytes
- SHA-256: `326f224d28c7cd807cebe96f88956f0dce4313d103043cc5b89d3a93b38f43e4`

### AddCam Native
- Target: ESP32-C3
- Image: `firmware/AddCam-Native-merged.bin`
- Flash offset: `0x0`
- Size: 4194304 bytes
- SHA-256: `0b63855b849d93a8b20aa8f830b29ae8c03cfa3d240645397cc0e80cf0cfaeaf`

The browser installer uses ESP Web Tools and the corresponding manifests in the `firmware` directory.
