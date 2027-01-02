# Seymour Duncan Invader Pickups (SH-8b / SH-8n)

The two magnetic pickups in this guitar. Even though they look nearly
identical on the outside, the **Seymour Duncan SH-8b (bridge)** and
**SH-8n (neck)** are voiced very differently: the bridge is wound to
**16.8 kΩ** for massive, heavy saturation, while the neck is wound way down
to **7.2 kΩ** with an **8 kHz resonant peak** so it stays warm, restrained,
and clear instead of turning into mud.

## Specs Side by Side (6-String)

Numbers come from [Seymour Duncan's Pickup Comparison Chart](https://www.seymourduncan.com/blog/latest-updates/pickup-comparison-chart)
(some retail guides list the neck slightly higher at 7.5 kΩ):

| Spec | SH-8b Invader Bridge | SH-8n Invader Neck |
| :--- | :--- | :--- |
| **DC resistance (6-string)** | **16.8 kΩ** | **7.2 kΩ** |
| **Resonant peak** | **5 kHz** | **8 kHz** |
| **Magnets & poles** | 3 ceramic bars, oversized hex poles | 3 ceramic bars, oversized hex poles |
| **Wiring** | 4-conductor, vacuum wax potted | 4-conductor, vacuum wax potted |
| **7-string DCR / peak** | 19.50 kΩ / 3.72 kHz | 8.89 kΩ / 5.73 kHz |
| **8-string DCR / peak** | 22.53 kΩ / 3.50 kHz | 9.82 kΩ / 5.51 kHz |

Product page: [Seymour Duncan Invader](https://www.seymourduncan.com/single-product/invader)

## Why They Sound and Behave Differently

* **Winding and output gap:** Dropping from 16.8 kΩ to 7.2 kΩ removes more
  than half the DC resistance, cutting output dramatically so switching to
  the neck doesn't drown your amp in low-end gain.
* **Shifted resonant peak:** Fewer coil turns lower the coil inductance,
  pushing the resonant peak up from **5 kHz** on the bridge to **8 kHz** on
  the neck. That keeps top-end articulation intact even though the strings
  swing wider over the neck position.
* **Built-in low-end filtering on the neck:** Because three ceramic magnets
  and oversized pole pieces create a wide magnetic field that naturally
  boosts bass, posters on the Seymour Duncan forums note that Seymour Duncan
  wires a series capacitor between the SH-8n's coils as a high-pass filter
  to trim boominess. (Forum claim, not verified against a factory source.)
* **Shared hardware:** Both models keep the same three ceramic bar magnets,
  12 oversized metal-oxide hex cap screws, nickel-silver baseplate, vacuum
  wax potting, and 4-conductor lead wire for coil-splitting or
  series/parallel wiring.

## How That Plays Out in Practice

* **SH-8b (Bridge):** Hits the amp with thick low-mids, heavy sub-bass
  weight, and crunchy treble — great for drop-tuned riffs, though it can get
  dark in already bass-heavy guitars.
* **SH-8n (Neck):** Despite the aggressive look, it plays surprisingly
  mellow and controlled, warming up bright guitars while holding clean and
  split-coil clarity.

## In this guitar

Each Invader runs as a series humbucker (white and red wires hard-soldered);
the toggles configure single / both-parallel / both-series. No tone knob or
capacitors — all sound sculpting happens in the DAW. The optical-pickup
platform work lives in
[marsairforce/optical_pickup](https://github.com/marsairforce/optical_pickup);
this configuration is the rollback while that is in lab mode.
