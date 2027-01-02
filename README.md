# Ibanez RG350EX

An Ibanez RG350EX with two Seymour Duncan Invader pickups
([SH-8b bridge / SH-8n neck notes](docs/invader-pickups.md)), custom switching,
and an onboard clean boost. This is partly an instruction manual for myself so
I can always remember how my guitar works, and partly in hopes it will be
interesting or thought provoking to other musicians. Feedback and ideas to
improve things are welcome.

![The guitar as it stands, with the printed pickguard, four toggles and one volume control](photos/2026/IMG_1523.jpg)

*The guitar as it stands now: printed pickguard, four toggles, one volume
control, no tone knob.*

## Current configuration

The guitar used to have eight switches: pickup selection, phase reversing,
coil series/parallel switching, and a tone control cut-out, giving
[20 different configurations](docs/history-eight-switch.md). In practice I
did not need all of those switches, so the guitar has been simplified to the
configurations I actually use:

* Just one pickup (neck or bridge)
* Both pickups in parallel
* Both pickups in series

Removed in the simplification:

* The phase-invert switch
* The coil split / coil series-parallel switches. Each pickup's white and red
  wires are now hard-soldered together, so each Invader always runs as a
  series humbucker.
* The tone control knob. Practically, I can use Reaper plugins to better
  sculpt the sound than a magic capacitor and a resistor.

The new switch configuration would have left holes in the old water-jet-cut
aluminium pickguard, so the pickguard is now 3D printed: I took a picture of
the old one, traced it, adjusted it, and printed it with only the holes the
current configuration needs, then moved the parts over. Being able to make
any arbitrary pickguard with arbitrary holes pretty quickly is a big change
from buying pickguard blanks for $60 and spending an afternoon with a drill
and box cutter manipulating the cutouts. The FreeCAD model is
[pickguard.FCStd](pickguard.FCStd).

![Aluminium pickguard beside the printed replacement](photos/2026/20261209_212721.png)

*Left: the old aluminium guard with its eight-switch holes. Right: the
printed guard with four toggle holes and one volume hole.*

![Printed pickguard in the slicer](photos/2026/20261209_212325.png)

The guitar sounds and works great now.

## Switch function

Four toggle switches cross-connect the two pickups. Each switch is a changeover
(SPDT) switch; only one pole of each DPDT toggle is used. The table below is
written in terms of the schematic connections, because which physical
direction of a toggle is which still needs to be confirmed against the guitar.

| Switch | Common | Position 1 | Position 3 |
|:-------|:-------|:-----------|:-----------|
| SW1 | Neck pickup black (high side) | Connected to output (volume control) | Connected to bridge pickup green |
| SW3 | Neck pickup green (low side) | Connected to ground | Connected to bridge pickup black |
| SW2 | Bridge pickup black (high side) | Connected to output (volume control) | Connected to neck pickup green |
| SW4 | Bridge pickup green (low side) | Connected to ground | Connected to neck pickup black |

Useful configurations, derived from the schematic:

| Mode | SW1 | SW3 | SW2 | SW4 | Notes |
|:-----|:---:|:---:|:---:|:---:|:------|
| Neck pickup only | 1 | 1 | 1 | 3 | Bridge pickup shorted out |
| Bridge pickup only | 1 | 3 | 1 | 1 | Neck pickup shorted out |
| Both, parallel | 1 | 1 | 1 | 1 | |
| Both, series | 1 | 3 | 3 | 1 | Output, then neck, then bridge, then ground |
| Both, series (other order) | 3 | 1 | 1 | 3 | Output, then bridge, then neck, then ground. Tonally identical to the row above. |
| Mute | 3 | 3 | 3 | 3 | Pickups form a closed loop, disconnected from the output |

There is a single 1 MΩ volume control and no tone control.

## Schematic (old design, captured for completeness)

This work was all iterative, so there was no schematic for it until
2026-12-30, when I drew one: pickup switching, volume, preamp, relay, TRS
power, and the DC-DC converter. This is the old design, captured for
completeness so it is not lost; treat it as a record of how it was done,
not as a verified as-built or a build specification for a new one.

![Old design wiring schematic](doc/old-design-wiring-schematic.png)

![Old design preamp schematic](doc/old-design-preamp-schematic.png)

The KiCad source is in [wiring/](wiring/): `ibanez.kicad_sch` is the top
sheet (pickup switching, volume, relay, TRS power, DC-DC converter) and
`preamp.kicad_sch` is the hierarchical preamp sheet. The [preamp/](preamp/)
folder holds the separate preamp board project.

> **Known schematic typo:** U2 is labelled TEC3-2410UI, which is a 3.3 V
> output variant and is not the part intended. The converter is something
> like a RAC20-15DK, but a low-voltage cousin of it: probably roughly
> 4-15 V in and 12 V single-ended out. It might have been the 12 V
> variant; the exact part number still needs to be confirmed and the
> symbol corrected in KiCad. Only the positive output is used, because
> the preamp runs on a single rail with a half-rail bias divider; the
> negative output, if the part has one, is unused. The point of the
> converter is simply to get more than 9 V for op-amp headroom. The
> voltage and current budget of the power injector on the TRS ring also
> still need to be recorded here.

## Clean boost circuit

I built a clean boost based on the TL071 op-amp inside the guitar, based on
the MXR Micro Amp. The gain works out to about 1 + 56 kΩ / (266 kΩ + 2.7 kΩ)
≈ 1.21, so just about 1:1.

The motivation here is not to produce a louder output, but to convert the
high impedance from the pickups into a low impedance signal to drive over the
patch cord. Even with the 20 foot patch cord I regularly use I can slightly
hear a difference with the tonal quality and the sustain of some higher
pitched notes when using the clean boost vs not using the clean boost.

It is powered by a stereo jack. The ring connector on the TRS connector
supplies power into the guitar from a pedalboard power injector box I made,
through a diode and an internal DC-DC converter. A relay (Coto 2342) connects
the jack tip to the preamp output when power is present, and falls back to
the passive volume-control output when it is not, so the guitar still works
as a regular passive guitar on a plain mono cable.

The clean boost circuit facilitated upgrading the jack connector. I got a
really good Switchcraft model, which randomly did not come with the mounting
hardware. A trip to the hardware store found some more special ass nut to fit
it, and then more drilling to make it fit. The jack now holds the patch cord
very well, and being fully shielded is less interface to pick up noise like
the old one was.

## Locking tuners

I replaced the stock tuners with locking tuners. These allow me to wind the
strings a little easier without needing to wind the string around a bunch of
times. I don't really need them with the locking nut, but I was curious what
they were about. I also wanted to replace the standard tuners because several
of them had a lot of random backlash and that made tuning somewhat
challenging.

## Actual Floyd Rose trem

I got tired of the shitty edge trem. The tremolo bar was so loose it was not
even useable. The shitty zinc block under it was not very tonally pleasing to
me, and the edges of the metal of the bridge against the posts were all
shitty and worn in. Because its a shitty bridge.

The actual Floyd Rose trem has a good feel to it, I think. I got the fat
brass sustain block to go with it, so more of a different sound from that as
well. I first ordered the 37 mm block, but it was just a bit too big to allow
me to get the back cover onto the guitar, and would touch your body as you
played. I later ordered a 32 mm block.

## Background

I got this in 2009 from Fleet Pro Sound. I think for whatever reason I was
missing my Mexican Strat after I sold it before moving back to Winnipeg
following the intern at Nortel. By now I was back in Ottawa and had wanted to
get back into guitar.

I tried to get into playing it but it sounded terrible.

So it sat in the furnace room for like a decade.

Now I brought it out, changed the pickups and the wiring and it is awesome
again.

I have a long history of modding guitars going back to the 1990s, when the
guitar I had in high school (a Mexican Fender Stratocaster) got the same
multi-switch treatment, with three Seymour Duncan Hot Rails pickups.

This repository was archived when I thought I was done with this guitar and
not going to update it more, until I tried to play it and the switch was
corroded and not working, the patch cord jack was flaky, and the knob was
loose. Enough to warrant a tune-up, and that led to the simplification above.

## History

The earlier eight-switch configuration, with its 20 modes, waveform analysis,
and the custom aluminium pickguard, is documented in
[docs/history-eight-switch.md](docs/history-eight-switch.md). The build log
from that era is in [CHANGES.md](CHANGES.md).

Optical pickup experiments for this guitar live in the separate
[optical_pickup](https://github.com/marsairforce/optical_pickup) repository.
