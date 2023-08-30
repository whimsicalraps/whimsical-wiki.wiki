*This page only relates to the special edition of Mangrove+PPM from late 2021. Aka: Tangerine edition*

On these modules, the original PCB had an issue where the core oscillator could fail to start oscillation when the case was first turned on. This issue arises in cases where the +12V and -12V power supply rails turn on at different times (separated by more than 50ms or so). Specifically cases with the Doepfer PSU3 were problematic.

## Workaround
In lieu of the board-level fix outlined below, the oscillator can be "jump started" by patching any clock or moving signal (eg LFO / VCO) to the SYNC jack on Mangrove. The oscillator will start on the first rising edge, after which the cable can be removed & the module should continue to operate normally.

## Board-level Update
The issue & fix is well explained in the [AB503 Application Note](https://www.soundsemiconductor.com/downloads/AB503.pdf) from Sound Semiconductor. This new revision of Mangrove uses 2 of the SSI2130 chips to operate the core & impulse oscillators.

The fix is applied to the backboard PCB on the Mangrove+PPM (the one with an illustration of mangroves). Below is the CAD view of the unmodified board:
![mangrove-ppm-startup-unfix](https://github.com/whimsicalraps/whimsical-wiki/assets/63741/804d8fb2-c657-4d34-b2eb-fffdb7507729)

And here is an indication of the board after the modification is performed. All blue-lines represent wires, and the blue-circles represent soldered connections. Our preferred solution is to use wire-wrap wire (very thin, flexible, and heat-resistant) to make the connections.
![mangrove-ppm-startup-fix](https://github.com/whimsicalraps/whimsical-wiki/assets/63741/f11e8696-a10b-47c8-9a87-88057456488d)

You'll need a standard pinout NPN transistor (any classic part should be fine. We use BC847 or BC849) and 2x 20k resistors. 0603 resistors are what we use, but 0805 or 1206 parts may make the soldering substantially easier.

Below are some images showing the soldered connections.

<img width="662" alt="MangrovePPM-startupfix-photo1" src="https://github.com/whimsicalraps/whimsical-wiki/assets/63741/690f49ec-badd-4747-9047-91ebbe48c354">

<img width="682" alt="MangrovePPM-startupfix-photo2" src="https://github.com/whimsicalraps/whimsical-wiki/assets/63741/d01314aa-a910-4f66-9c05-f457c71da223">


IMPORTANT: once you've got the soldered parts in the right place & have tested the module, we highly recommend fixing the parts to the board with some hot-glue. This is particularly important for the transistor & resistors as they are only connected to the PCB by one leg of the transistor tacked to a diode. We also hot-glue the other ends of the wire-wrap too to make things extra stable.

This modification is not for the faint-of-heart, but if you have issues in the process we're happy to help get the module working again properly. Send us an email to service@whimsicalraps.coma

TODO add board pics
