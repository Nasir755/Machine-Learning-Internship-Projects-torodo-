# Error review (15 recordings)

Scheme B made only 6 mistakes, so the 9 correct recordings with the lowest confidence were added. Confidence is the model's probability.

| Recording | Result | What is visible / likely reason | Group |
|---|---|---|---|
| LV-0106 | bearing_wear → normal | Clear 10 Hz beat; ringing near 270 Hz looks ordinary, extra high-frequency content is weak. | 2 |
| LV-0117 | belt_slip → normal (0.99) | Peak at 9.9 Hz, almost normal speed; only a small shoulder beside it. | 1 |
| LV-0122 | bearing_wear → normal | Normal-looking beat and harmonics; only small spikes at 600-850 Hz. | 2 |
| LV-0134 | belt_slip → normal | Peak at 9.9 Hz; beat height varies, which no feature measures well. | 1 |
| LV-0144 | misalignment → normal | Strong 20 Hz and 30 Hz lines are visible, but the model still missed it (loom B-06). | 3 |
| LV-0156 | belt_slip → normal | Peak at 9.7 Hz, slightly low; otherwise like a normal loom. | 1 |
| LV-0091 | normal, unsure (0.40) | Peak at 9.75 Hz, a little below 10 Hz. | 4 |
| LV-0069 | normal, unsure | Speed 9.8 Hz; ringing near 200 Hz, side bumps near 50 Hz. | 4 |
| LV-0033 | normal, unsure | Speed 9.8 Hz; ringing near 200 Hz like the slip recordings. | 4 |
| LV-0172 | normal, unsure | Speed 9.8 Hz; ringing near 200 Hz. | 4 |
| LV-0019 | normal, unsure | Speed 9.75 Hz; ringing near 200 Hz. | 4 |
| LV-0098 | normal, unsure | Speed 9.8 Hz; large slow wave, ringing near 200 Hz. | 4 |
| LV-0085 | misalignment, unsure (0.46) | 20 Hz line much taller than 10 Hz, yet low confidence (loom B-06). | 3 |
| LV-0061 | misalignment, unsure | Same pattern as LV-0085 on the same loom. | 3 |
| LV-0159 | normal, unsure | Speed 9.75 Hz, slightly low. | 4 |

## Groups

1. **Mild belt slip looks normal** (3 errors): speed is only just below 10 Hz.
2. **Weak bearing wear** (2 errors): few high-frequency bursts.
3. **Misalignment on loom B-06** (1 error, 2 unsure): visible double-speed line; possibly too few similar looms in training.
4. **Normal loom A-05, slightly slow** (7 unsure): resembles mild belt slip.

**Solve group 1 first.** It has the most real errors, a missed fault is costly, and one was missed with 0.99 confidence. Try a beat-to-beat timing feature, and compare each loom with its own earlier readings.
