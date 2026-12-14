# Water Usage Sonification

A Pure Data group project for *Sonic Interaction Design*, taught by Katharina Groß-Vogt at IEM/KUG.

The goal is to make cumulative water usage throughout the day audible. The current starter patch simulates a tap with a slider, estimates the consumed volume and maps the accumulated volume to the pitch of a simple sine tone. The sound is a placeholder for later sound design.

## Getting started

1. Install [Pure Data Vanilla](https://msp.ucsd.edu/software.html). See [Dependencies](DEPENDENCIES.md).
2. Download and extract the repository ZIP, or clone it with Git.

   ```sh
   git clone https://github.com/youngZwiebelandtheGemuseBeat/water_usage_sonification.git
   cd water_usage_sonification
   ```

3. Open `wasser_start_kontinuierlich.pd` in Pd. The latest supplied revision is named `wasser_start_kontinuierlich(1).pd`. Open that file instead if it has not been renamed.
4. Enable **DSP** in Pd and click **Start** in the patch to begin counting.
5. Move the slider to simulate opening the tap. Close it by moving the slider to zero. Open it again to hear the tone continue from the accumulated volume.
6. Click the `0` message next to **Reset** to clear the counter.

No Bela board, sensor, microphone, external library or additional patch is required for this starter.

## How it works

The slider represents an assumed flow rate between 0 and 6 litres per minute. Every 20 ms, the patch adds the estimated volume consumed during that interval to the counter. The counter controls the pitch, while the current flow rate controls the amplitude.

| Tap position | Flow rate | Volume after 10 s | Pitch increase |
| --- | --- | --- | --- |
| Closed | 0 l/min | 0 l | 0 Hz |
| 25% | 1.5 l/min | 0.25 l | 25 Hz |
| 50% | 3 l/min | 0.5 l | 50 Hz |
| Fully open | 6 l/min | 1 l | 100 Hz |

These are ideal simulation values, assuming the counter is running and the flow remains constant.

## Patch objects

| Object | Purpose |
| --- | --- |
| `hsl` | Horizontal slider simulating tap opening as a flow rate of 0–6 l/min. |
| `l/min` | Number box displaying the current simulated flow rate. |
| `tgl` (Start) | Starts or stops counting, independently of DSP. |
| `[metro 20]` | Sends a bang every 20 ms while counting is enabled. |
| `[f 0]` | Stores the current flow at its right inlet and outputs it when its left inlet receives a bang. |
| `[/ 3000]` | Converts l/min to litres per 20 ms interval. One minute contains 3,000 such intervals. |
| `[+ 0]` | Adds the interval volume to the previous total stored at its right inlet. |
| `Liter_gesamt` | Number box displaying the accumulated volume in litres and feeding it back to the adder. Intended label: `counter_water`. |
| `0` (Reset) | Message that sets the accumulated volume to zero. |
| `[* 100]` | Maps accumulated volume to a pitch increase of 100 Hz per litre. |
| `[+ 220]` | Adds the base frequency of 220 Hz. |
| `[pack f 20]` | Combines the target frequency and a 20 ms ramp duration into a list. |
| `[line~]` | Produces a signal-rate ramp between successive target frequencies for smooth pitch changes. |
| `[osc~ 220]` | Generates a sine tone at the incoming frequency. |
| `[* 0.01]` | Maps flow rate to an amplitude factor of 0–0.06. |
| `[*~ 0]` | Applies the amplitude factor to the sine signal. |
| `[dac~ 1 2]` | Sends the same audio signal to the left and right output channels. |

The counter is still labelled `Liter_gesamt` in the supplied patch. To rename it, right-click the number box, open **Properties** and set its **Label** to `counter_water`. This changes only the label, not the wiring or calculation.

## Signal flow

```mermaid
flowchart TD
    slider["Tap slider · 0–6 l/min"] --> flow["Current flow"]
    start["Start"] --> metro["metro 20"]
    metro --> store["f 0 · read flow"]
    flow --> store
    store --> convert["/ 3000"]
    convert --> add["+ 0"]
    add --> total["Water counter · litres"]
    total -->|Previous total| add
    reset["Reset · 0"] --> total
    total --> pitch["* 100, + 220"]
    pitch --> ramp["pack f 20, line~"]
    ramp --> osc["osc~ 220"]
    flow --> gain["* 0.01"]
    osc --> mult["*~ 0"]
    gain --> mult
    mult --> output["dac~ 1 2"]
```

## Checking the starter patch

- [ ] With the slider at zero, the counter does not increase and the tone is silent.
- [ ] With **Start** enabled and the slider above zero, the counter increases and the tone rises smoothly.
- [ ] A larger opening increases the counter and pitch more quickly.
- [ ] Closing the simulated tap retains the total. Reopening resumes counting from that value.
- [ ] Reset clears the counter and returns the target frequency to 220 Hz.
- [ ] Turning **Start** off stops counting but does not mute the tone if the slider is above zero.

## Current limitations and next steps

- The slider assumes a linear relationship between opening and flow. No real water consumption is measured yet.
- The 6 l/min maximum is a provisional simulation parameter. A real tap needs calibration.
- The counter is held in memory during the Pd session. There is no automatic daily reset, persistent storage or daily history yet.
- Pitch grows without a defined upper limit. Amplitude changes directly with the slider. The sine tone is only a test signal, not the final sound design.
- Connect a suitable position sensor to Bela later. An accelerometer can measure static tilt where the tap geometry allows it. A gyroscope alone measures angular velocity, not absolute static position.
- Calibrate the sensor against actual flow rates, then replace the slider input without changing the basic accumulation and sound mapping.

## Earlier microphone-based prototype

The existing project documentation describes a separate microphone-based tap detector in `Wasserhahn.pd`. It reports a binary tap state using band levels, pitch quality, adjustable thresholds and EQ. It does not provide a calibrated flow rate or total volume, and is not connected to the starter patch.

The earlier detector's setup and calibration notes are preserved below for use if those files remain in the repository. Its current source files were not supplied for this documentation update.

### Detector setup and calibration

Open `Wasserhahn.pd`, click **Audio-Einstellungen**, select a microphone on input channel 1, allow microphone access if prompted, and enable DSP. The display reads **AUS**, **EIN** or **PAUSE**.

- Compare the **Bandpegel** with the tap closed and with a weak stream. Set the **EIN** and **AUS** thresholds between those readings, with **EIN** above **AUS**. The defaults are −45 and −50 dBFS.
- The detector checks energy across two frequency bands and how strongly pitched the raw microphone signal is. It switches on after 300 ms at or above the **EIN** threshold with the expected sound profile. It switches off after 350 ms at or below the **AUS** threshold or when the sound profile stays unsuitable for that long.
- Adjust the high- and low-pass frequencies to redraw the EQ curve, or draw on the curve with Edit Mode off. **Startwerte** restores the default cutoff frequencies (1,300 and 9,700 Hz) and thresholds.

The detector uses one audio input and has no audio output. It reports a binary state from sound. Flow rate and water volume are outside the current prototype.

### Checking the detector

After calibration, use this checklist at the tap.

- [ ] With the tap closed, the display reads **AUS**.
- [ ] With a weak, steady stream, the display changes to **EIN**. After closing the tap, it returns to **AUS**.
- [ ] Brief background noise with the tap closed leaves the display at **AUS**.
- [ ] With DSP off, the display reads **PAUSE**.

### Detector signal flow

```mermaid
flowchart LR
    mic["Microphone · channel 1"] --> fft["spektrumanzeige~ · FFT and EQ"]
    fft --> spectrum["Raw spectrum display"]
    fft --> level["Band level"]
    fft --> bands["bandkante~ · two-band levels"]
    mic --> pitch["sigmund~ · pitch quality"]
    bands --> profile["Sound-profile check"]
    pitch --> profile
    profile --> detection["Thresholds and hold times"]
    level --> detection
    detection --> state["Tap state"]
```

## Project files

| File | Purpose |
| --- | --- |
| `wasser_start_kontinuierlich.pd` | Standalone slider-based starter patch. The supplied revision has the filename suffix `(1)`. |
| `Wasserhahn.pd` | Earlier microphone-based detector, as documented previously. |
| `abstractions/spektrumanzeige~.pd` | Earlier detector's FFT, EQ and spectrum display. |
| `abstractions/bandkante~.pd` | Earlier detector's two-band filter. |
| `docs/wasserhahn-signalfluss.html` | Earlier detector's German signal-flow diagram and timing example. |
| [`AGENTS.md`](AGENTS.md) | Project development instructions. |
| [`DEPENDENCIES.md`](DEPENDENCIES.md) | Dependencies and platform notes. |
| [`CHANGELOG.md`](CHANGELOG.md) | Changes to the project by release. |

## Authors

Luca Candussi, Stefano Motta, and Melina Daniela Trummer.

## License

[MIT License](LICENSE).
