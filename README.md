# ZANS firmware releases

Firmware update files for the ZANS pendant (board `zans-c3`).

Devices download `manifest.json` from the latest release, check its signature
(ECDSA P-256, key built into the firmware), then fetch the `.bin` it names and
verify its size and SHA-256 before installing. Files that are not signed with
the ZANS release key are rejected by the device.

Source code is not published here.
