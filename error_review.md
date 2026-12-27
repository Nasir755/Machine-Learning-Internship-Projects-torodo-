
# Error Review

## Project
Loom Fault Classifier from Vibration Data

## Model
Random Forest

## Testing Results

- Total test recordings: 44
- Correct predictions: 12
- Incorrect predictions: 32

## Incorrect Predictions

       Actual     Predicted  Correct    filename
       normal        Normal    False lv_0091.wav
 misalignment    misaligned    False lv_0164.wav
       normal       NORMAL     False lv_0074.wav
       Normal        normal    False lv_0186.wav
       normal        Normal    False lv_0088.wav
mis-alignment    misaligned    False lv_0097.wav
 Misalignment    misaligned    False lv_0079.wav
  ok - normal        normal    False lv_0208.wav
       normal        Normal    False lv_0219.wav
 bearing-wear  bearing wear    False lv_0145.wav
       normal   ok - normal    False lv_0084.wav
belt slipping     belt slip    False lv_0129.wav
       normal     belt_slip    False lv_0030.wav
       Normal        normal    False lv_0094.wav
       normal       NORMAL     False lv_0116.wav
      NORMAL         Normal    False lv_0159.wav
       Normal        normal    False lv_0093.wav
  ok - normal        normal    False lv_0110.wav
       normal       NORMAL     False lv_0036.wav
       normal belt slipping    False lv_0167.wav
 misalignment    misaligned    False lv_0004.wav
   misaligned  misalignment    False lv_0107.wav
  ok - normal        normal    False lv_0169.wav
       normal       NORMAL     False lv_0031.wav
   misaligned  Misalignment    False lv_0055.wav
       Normal belt slipping    False lv_0056.wav
 bearing_wear      BRG WEAR    False lv_0162.wav
    belt slip belt slipping    False lv_0109.wav
     BRG WEAR  bearing wear    False lv_0175.wav
mis-alignment  Misalignment    False lv_0138.wav
       normal       NORMAL     False lv_0025.wav
      NORMAL         normal    False lv_0102.wav

## Review Notes

Incorrect predictions should be manually inspected.
Possible causes may include overlapping vibration patterns,
noisy recordings, recording quality, or similar fault signatures.

No cause should be considered confirmed without inspecting
the corresponding recording and its metadata.
