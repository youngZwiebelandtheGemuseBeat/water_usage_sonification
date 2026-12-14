# Dependencies

## Required

- [Pure Data Vanilla](https://msp.ucsd.edu/software.html). On Apple Silicon, use a native ARM64 or universal build.
- An audio output device to hear the sonification. No audio input is required.

Open `counter_water_1.pd` directly in Pd. The patch uses standard Pd Vanilla objects and GUI elements. No external packages, additional patches, samples, datasets or internet connection are required at runtime.

## Planned hardware

- Bela board for standalone sensor processing and audio output.
- A suitable position or orientation sensor to estimate tap opening. The sensor type, interface and calibration are yet to be determined.

Neither is required for the slider-based simulation. Hardware integration is not implemented in the current patch.

## Verification

The patch source and connection indices have been inspected. Runtime compatibility with specific Pd versions, operating systems and Bela has not been verified in this documentation update.
