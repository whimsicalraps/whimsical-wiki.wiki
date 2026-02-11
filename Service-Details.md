# Part Numbers for Service

Parts numbers & some ordering sources for replacement parts. The most common issues we see on our modules are scratchy pots & blown resettable fuses (specifically on modules made prior to 2017).

## Potentiometers
_Used on: Mangrove, Three Sisters, Cold Mac, Just Friends._
Linear 10k (B10K) with D-shaft

US: [Mouser](https://www.mouser.com/ProductDetail/Alpha-Taiwan/RD901F-40-15F-B10K-00DL1?qs=1mbolxNpo8eEwO1hUJUOSQ%3D%3D)
UK / EU: [Thonk](https://www.thonk.co.uk/shop/alpha-9mm-pots-dshaft/) (You'll need the B10K version)

Knobs are Sifam/Selco, widely available through different suppliers (eg. [Thonk](https://www.thonk.co.uk/shop/intellijel-black-knobs/)). Though we use a few size and color variants for different controls, all include a line and are 'regular', meaning the line is on the curved side of the D.

* Grey Small Skirt D: _eg. Mangrove's AIR & FINE, FM on Three Sisters and Just Friends, Silhouette's modulator_
* Black Small Skirt D: _eg. Mangrove's BARREL, SPAN on Three Sisters, etc._
* Black X-Large D: _eg. Mangrove's PITCH, FREQ on Three Sisters, TIME on Just Friends, Silhouette's SPOT_

_Let us know if you find any local suppliers so we can add them to this list!_

Steps for repair:
1. Remove the backboard PCB
For Just Friends, this just requires a small-ish screwdriver to remove the 2 screws that hold the clouds board on.
For the other modules, grip the main PCB (with the hardware components attached) in one hand, and gently work the other board off the back. Always start at the connectors between boards, and make sure you release both connectors before pulling too hard. The backboard should remain roughly in the same plane as the front as you pull it away.

2. Remove the Knobs
This is surprisingly easier if you wear some rubber gloves, or better yet the latex-dipped cloth gloves. Hold the module steadily in one hand, making sure to grip it by the edges of the faceplate, then pull the knobs off one at a time with the other hand. These can be *very* stubborn, but this is the way.

3. Remove all nuts
You can use pliers here, but be *very* careful as it's so easy to scratch the faceplate.
If you want to get appropriate drivers, these should be pretty universal between modules:
* Pots use a 10mm socket. You can probably go up to 10.5mm or 13/32". The trick here is you need one with a long head so it can pass down over the pot shaft.
* Jacks use an 8mm socket, but we use an 5/16" driver in house (close enough).
When tightening the nuts, Pots should be barely tighter than finger tight - the nuts have grease on them which stops them from releasing, and excess tension can lead to faceplate warping and enough damage to the pots. Jacks on the other hand should be quite tight -- no need to be superman, but give them a good turn so they don't ever come loose in general use.

4. Remove the potentiometer
The safest way to avoid damaging the PCB is to cut all the legs of the pot with edge-cutters. Once the body of the pot is removed, you can remove the pins from the PCB one at a time. This avoids the need to apply a lot of heat to the whole area which can lead to damaging the circuit board.

Make sure you haven't crimped the pins in the process of cutting them. If the metal appears bent or folded, use some pliers to straighten them back out.

Now for each pin, add a little fresh solder and hold your iron onto the pin you're removing. While keeping the iron on the pin, lift the PCB off your desk, then tap it down onto your work surface. The idea is that the pin will be surrounded by molten solder, and the force of hitting the desk will eject the pin (along with some solder) onto the desk. You likely won't get this first try, but adding a little extra solder each time can be very helpful.

5. Prepare the pads
After successfully getting the pins out, you should use some desoldering braid to suck any residual solder out of the pads. I like to use the super narrow kind (0.075" / 1.91mm): https://octopart.com/q-c-25-easy+braid-2137963?r=sp

Finally, clean up any residual burn marks or flux before installing the new pot. Do *not* use alcohol to clean the top side of the PCBs (where the pots mount) as the alcohol can dry out the lubricant and lead to more scratchy pots! You *can* do it, but be very careful and use a cotton-bud to apply it (probably best to wipe it on your work surface first to make sure there's not a lot of moisture coming off).

6. Install the new potentiometer
Now you can simply push your new pot into place. If you encounter a lot of resistance you probably still have some solder in one or more of the pins. Hold the board up to a light and look for clear, open holes.
Make sure the pot is pressed securely into place -- it should be stable, resting on the PCB.
Now solder it in place. Start with the 3 signal pins closest together, then turn it over to confirm the alignment is correct.
Lastly solder the 2 side-legs which ground the casing, and provide mechanical stability -- These legs take substantially longer to heat up & need more solder than the other legs. Be patient, and make sure you see the solder flow down into the hole. This can take around 3-5seconds especially if you have a lower-powered iron.

7. Reassemble
It's probably a good idea to do a quick test that your repair worked before putting everything back together (the dis/assembly process is the majority of a repair's time).
Everything goes back together the same way it came apart. Pay special attention that all pins are aligned when re-connecting a backboard PCB. Newer designs have keyed connectors so you can't mess this up, but the older modules rely on you aligning all the pins manually.
Now *Double check you have aligned the pins correctly*.
You should now be ready to power-on and do a quick test to make sure everything is working as expected!

If anything goes wrong, you can always email us at our service@ address.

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
