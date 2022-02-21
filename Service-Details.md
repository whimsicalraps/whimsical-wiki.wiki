# Part Numbers for Service

Parts numbers & some ordering sources for replacement parts. The most common issues we see on our modules are scratchy pots & blown resettable fuses (specifically on modules made prior to 2017).

## Potentiometers
_Used on: Mangrove, Three Sisters, Cold Mac, Just Friends._
Linear 10k (B10K) with D-shaft

US: [Mouser](
https://www.mouser.com/ProductDetail/Alpha-Taiwan/RD901F-40-15R1-B10K-00DL1?qs=%2Fha2pyFaduggnhxlWHlpNBXohwCQ8cHzLGWzk%2FN%2FFjbG4U5VyHlZ300jWZCiFWmT&utm_source=octopart&utm_medium=aggregator&utm_campaign=311-1940F-15R1-B10K&utm_content=Alpha%20(Taiwan))
UK / EU: [Thonk](https://www.thonk.co.uk/shop/alpha-9mm-pots-dshaft/) (You'll need the B10K version)

## W/ Spare Parts
Front panel screws: [McMaster](https://www.mcmaster.com/92949A076/)
Requires 0.050" or 1.27mm driver

PCB screws: [McMaster](https://www.mcmaster.com/catalog/126/3226)
Requires: Torx T6 driver

## Resettable Fuses
All our modules use the same PTC resettable fuses.
Murata PRG21BC2R2MM1RA: [Octopart - Find a supplier](https://octopart.com/search?q=PRG21BC2R2MM1RA)

Instructions for installation [here](https://www.whimsicalraps.com/pages/fuse-replacement-guide).

# Rare but Solvable Repair Issues
### General

When replacing pots you'll need an Alpha 9mm 10k Linear, vertical-mount potentiometer with D-shaft & 15mm shaft. The best way to get the bad pot out is to use edge-cutters to clip out the pot on the panel-side of the PCB (be extra careful on Cold Mac & Just Friends where there are surface mount parts on this side of the board). Once the main body of the pot is clipped off, turn the PCB over & add some flux (or fresh solder) to the remaining pins, heat them up for ~5 seconds, then gently push the legs through the hole toward the panel side of the PCB. Clean up with some solder braid (or a solder sucker if you prefer).

Don't use alcohol or any other solvent on the potentiometer side of the PCB (you can carefully use a tiny amount on the solder-side if you want to clean up the flux residue).

### Three Sisters

**Symptom: Module suddenly stops processing audio (especially in high-powered cases). Sound may pass very quietly.**
Cause: Fuses have been blown & need to be replaced (particularly on old modules from 2017 or before)
Remedy: Replace fuses (see above for part number)
Reference: [Fuse replacement guide](https://vimeo.com/manage/videos/168083118)

**Symptom: Crackly sound when turning the FREQ or SPAN knobs**
Cause: Potentiometer lubricant has seized up, or the internals have oxidised
Remedy1: Turn all knobs back and forth through their rotation 20 to 30 times. This will help squeeze the lubricant flat
Remedy2: If the first approach doesn't work, you'll need to replace the potentiometers. See above.

### Just Friends

[Assembly walkthrough](https://vimeo.com/manage/videos/200746025/)

**Symptom: MIX jack stops working, or is intermittent when jiggling the cable**
Cause: FM jack's metal shield pierces the soldermask and shorts a signal to ground
Remedy: Replace FM jack after trimming the metal shield where it would pierce the soldermask (you'll see the mark)

**Symptom: Using RUN jack causes modular to reset.**
Cause: Unmodified RUN jack from the original run. May momentarily short the -12V rail to ground.
Remedy: Replace the RUN jack after clipping the 'switch' pin (nearest the bottom of the module), and soldering a through-hole 6.8k to 8.2k resistor in line.
Reference: [Demonstration Video](https://vimeo.com/manage/videos/200744581)

**Symptom: All lights on when stopped, but module still works (though sounds strange)**
Cause: -12V fuse has blown, or is damaged.
Remedy: Replace PTC (PF1) at top-right of PCB when looking from above.
You don't need to fully disassemble to replace this is you're patient & careful.

**Symptom: Ramp & Curve knobs only work clockwise of noon. With both of these knobs fully clockwise the sound is a symmetrical triangle wave.**
Cause: The codec voltage reference is bridged to ground.
Remedy: TODO I don't fully remember. I think it could be another jack that pierces the soldermask? Which one?

### Mangrove

**Symptom: The oscillator frequency (or formant setting) seems to drift around, and randomly jumps a few semitones**
Cause: The FINE or PITCH potentiometers have gone bad (or FORMANT knob if SQUARE out is stable), likely caused by the grease seizing up.
Remedy1: Turn all knobs back and forth through their rotation 20 to 30 times. This will help squeeze the lubricant flat
Remedy2: If the first approach doesn't work, you'll need to replace the potentiometers. See above.
