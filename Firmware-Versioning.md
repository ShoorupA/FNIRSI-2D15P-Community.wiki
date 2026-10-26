
# Firmware Versioning

The FNIRSI 2D15P Community MOD uses separate version numbers for the Application (APP) and FPGA firmware.

## Version Structure

The complete MOD version consists of four numbers:

**APP Major.APP Minor.FPGA Major.FPGA Minor**

| Firmware | APP Version | FPGA Version | Full Version |
|---|---|---|---|
| Original FNIRSI | v2.7 | v0.7 | v2.7.0.7 |
| Community MOD | v1.0 | v0.0 | v1.0.0.0 |

## Versioning Rules

- **APP version:** Updated when changes are made to the application firmware, including the user interface, menus, controls, or application functionality.
- **FPGA version:** Updated only when changes are made to the FPGA firmware.
- **FPGA v0.0:** Indicates that the original FNIRSI FPGA firmware has not been modified.

The APP and FPGA versions are maintained independently. Changes to one component do not require a version change in the other.

## Original Firmware and MOD Versions

The Community MOD version is independent of the official FNIRSI firmware version.

For example, **MOD v1.0.0.0** is based on official **FNIRSI firmware V2.7.0.7**.

The original firmware version and update filename remain unchanged.

Only maintainer-tested and approved MOD versions are published through GitHub Releases.
