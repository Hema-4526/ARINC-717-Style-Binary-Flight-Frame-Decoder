# ARINC 717-Style Binary Flight Frame Decoder

A lightweight Python simulation and decoder for raw binary Flight Data Recorder (DFDR) subframes, modeled on ARINC 717 concepts.

## Objectives
- Pack and decode mock 12-bit binary flight recorder words organized into subframes with sync words.
- Map raw binary values to verified engineering units using aircraft-specific parameter configuration maps (scale, offset, min/max bounds).
- Detect sync-loss and out-of-range values to log corrupted frames and protect downstream flight data integrity.

## Planned Structure
```text
arinc-717-frame-decoder/
├── config/
│   └── parameter_map.json       # Word slot, scale factor, offset, and bounds
├── data/                        # Sample raw .bin & decoded .csv files
├── src/                         # Bitwise encoder/decoder & integrity logger
└── README.md
