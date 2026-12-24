# Flight display firmware

This repository hosts firmware releases for a 64x32 LED display that shows the
nearest airborne plane.

Each release has two files:

- `firmware.bin`: the firmware image.
- `manifest.json`: the version, size, SHA-256 hash, and signature.

The display checks the latest release every hour. It installs only newer
versions with a valid signature.
