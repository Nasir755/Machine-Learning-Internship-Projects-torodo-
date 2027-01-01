# Cleaning log

Log sheet rows: 224. Usable recordings: 201.

## Dropped (rules from field-notes.md, applied in order)

| Item | Rule | Reason |
|---|---|---|
| lv_0225.wav | 1 | WAV file has no row in the log sheet |
| LV-0223 | 2 | WAV file is missing |
| LV-0224 | 2 | WAV file is missing |
| LV-0217 | 3 | byte-for-byte copy of LV-0156 |
| LV-0218 | 3 | byte-for-byte copy of LV-0163 |
| LV-0219 | 3 | byte-for-byte copy of LV-0003 |
| LV-0220 | 3 | byte-for-byte copy of LV-0126 |
| LV-0221 | 3 | byte-for-byte copy of LV-0017 |
| LV-0222 | 3 | byte-for-byte copy of LV-0132 |
| LV-0006 | 4 | no condition typed; predicted at the end |
| LV-0008 | 4 | no condition typed; predicted at the end |
| LV-0052 | 4 | no condition typed; predicted at the end |
| LV-0058 | 4 | no condition typed; predicted at the end |
| LV-0104 | 4 | no condition typed; predicted at the end |
| LV-0180 | 4 | no condition typed; predicted at the end |
| LV-0009 | 5 | sensor disconnected (std about 0.0003 g, below 0.01 g) |
| LV-0141 | 5 | sensor disconnected (std about 0.0003 g, below 0.01 g) |
| LV-0166 | 5 | sensor disconnected (std about 0.0003 g, below 0.01 g) |
| LV-0184 | 5 | sensor disconnected (std about 0.0003 g, below 0.01 g) |
| LV-0046 | 6 | saturated: 16 samples in a row at the 16-bit limit |
| LV-0076 | 6 | saturated: 18 samples in a row at the 16-bit limit |
| LV-0121 | 6 | saturated: 16 samples in a row at the 16-bit limit |
| LV-0136 | 6 | saturated: 32 samples in a row at the 16-bit limit |
| LV-0176 | 6 | saturated: 16 samples in a row at the 16-bit limit |

## Fixes

1. **Sample rate.** The starter loader assumed 2000 Hz. Some Hall C files have 4000 Hz in the WAV header (35 of the usable ones). The rate is now read from the header, and those files are resampled to 2000 Hz with an anti-alias filter so all recordings cover 0-1000 Hz.
2. **Sensor offset.** The mean is removed before features are computed.
3. **Label spellings.**

| Typed by technician | Used label |
|---|---|
| `normal` | normal |
| `Normal` | normal |
| `ok - normal` | normal |
| `NORMAL ` | normal |
| `bearing_wear` | bearing_wear |
| `misalignment` | misalignment |
| `mis-alignment` | misalignment |
| `misaligned` | misalignment |
| `belt slipping` | belt_slip |
| `belt_slip` | belt_slip |
| `Bearing Wear` | bearing_wear |
| (empty) | no label |
| `Misalignment` | misalignment |
| `bearing-wear` | bearing_wear |
| `BRG WEAR` | bearing_wear |
| `Belt Slip` | belt_slip |
| `belt slip` | belt_slip |
| `bearing wear` | bearing_wear |

The `note` column was not used as a model input. The WAV files were not changed.
