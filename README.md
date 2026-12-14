# Water Usage Sonification

A Pure Data group project for *Sonic Interaction Design*, taught by Katharina Groß-Vogt at IEM/KUG.

The goal is to make cumulative water usage throughout the day audible. The starter patch simulates a tap with a slider, estimates the consumed volume and maps the accumulated volume to the pitch of a simple sine tone. The sound is a placeholder for later sound design.

## Getting started

1. Install [Pure Data Vanilla](https://msp.ucsd.edu/software.html). See [Dependencies](DEPENDENCIES.md).
2. Download and extract the repository ZIP, or clone it with Git.

   ```sh
   git clone https://github.com/youngZwiebelandtheGemuseBeat/water_usage_sonification.git
   cd water_usage_sonification
   ```

3. Open [`counter_water_1.pd`](counter_water_1.pd) in Pd.
4. Enable **DSP** in Pd and click **Start** in the patch to begin counting.
5. Move the slider to simulate opening the tap. Close it by moving the slider to zero. Open it again to hear the tone continue from the accumulated volume.
6. Click the `0` message next to **Reset** to clear the counter.

No Bela board or external sensor is required to run the starter patch.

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
| Water counter (number box) | Displays the accumulated volume in litres and feeds it back to the adder. |
| `0` (Reset) | Message that sets the accumulated volume to zero. |
| `[* 100]` | Maps accumulated volume to a pitch increase of 100 Hz per litre. |
| `[+ 220]` | Adds the base frequency of 220 Hz. |
| `[pack f 20]` | Combines the target frequency and a 20 ms ramp duration into a list. |
| `[line~]` | Produces a signal-rate ramp between successive target frequencies for smooth pitch changes. |
| `[osc~ 220]` | Generates a sine tone at the incoming frequency. |
| `[* 0.01]` | Maps flow rate to an amplitude factor of 0–0.06. |
| `[*~ 0]` | Applies the amplitude factor to the sine signal. |
| `[dac~ 1 2]` | Sends the same audio signal to the left and right output channels. |

## Signal flow

```mermaid
flowchart TD
    slider["Tap slider · 0–6 l/min"] --> flow["Current flow"]
    start["Start"] --> metro["metro 20"]
    metro -->|Bang| store["f 0"]
    flow -->|Store flow| store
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

## Next steps

- Replace the slider with calibrated sensor readings from the tap handle using Bela.
- Explore sound mappings that communicate accumulated water usage intuitively.
- Define a daily reset, persistent storage and a suitable pitch or intensity range for longer usage periods.

The current patch estimates volume rather than measuring it. The counter is reset manually and is not stored across patch restarts. The pitch mapping has no upper limit, so it is intended for short demonstrations rather than full-day operation.

## Project files

| File | Purpose |
| --- | --- |
| [`counter_water_1.pd`](counter_water_1.pd) | Standalone slider-based starter patch. |
| [`DEPENDENCIES.md`](DEPENDENCIES.md) | Software and hardware requirements. |
| [`CHANGELOG.md`](CHANGELOG.md) | Changes to the project by release. |

## Authors

Luca Candussi, Stefano Motta, and Melina Daniela Trummer.

## License

[MIT License](LICENSE).
