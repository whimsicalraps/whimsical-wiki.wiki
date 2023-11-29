# Run Jack Upgrade

This upgrade is only for version1 Just Friends (2017 edition with silver-clouds on the back panel). The upgrade avoids a situation where the RUN jack can momentarily push -12V back into the source that is attached to the RUN jack when the cable is inserted. In general our modules are resilient to this kind of thing, but some other manufacturers modules may be sensitive to this and having the upgrade performed will protect against any damage.

## Does my module need the upgrade?

When you look at the back of your Just Friends, check to see if the "clouds" backboard has a silver or gold metal. If it has silver, then your module may need the upgrade

## Does my module already have the upgrade?

Holding the module look at the left profile, and find the side of the RUN jack. If you see a sticker with a high-heel emoji then your module has already been upgraded and should be safe for use with all modules. A few modules will have the high-heel drawn on with a permanent marker (these were fixed in the field by people without the official sticker). If you want to test that the upgrade is effective, measure the resistance between Tip and Switch of the RUN jack with a multimeter (these are the top & bottom pins of the jack) -- a working upgrade will measure between 5k & 10k between those two points. Higher resistance infers the upgrade has broken, while lower resistance (or zero resistance) infers the upgrade has not been performed or has failed.

## Will you upgrade my module?

Yes, we can do this upgrade for you. The price (as of 2023) is $35USD (USA) or $70USD (Worldwide) which includes the cost of us shipping it back to you. Please contact service@whimsicalraps.com to arrange the repair.

## Can I upgrade it myself?

If you have some soldering skills & good amount of patience, you can do this yourself:

<iframe width="560" height="315" src="https://www.youtube.com/embed/JnCPCNFpEO0?si=dQv-0Ah2iYyVKuN7" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Watch a casual walkthrough of the process in this video: https://vimeo.com/manage/videos/200744581

You will also need to make your own modified jack to insert (the video doesn't cover this step). This is the hardest part and can be a little frustrating getting the resistor soldered securely into the jack. Be patient, and prepared to start again with a new jack or resistor if things go awry. Here's a few helpful pictures to guide you through the process:

You'll need a replacement jack and an 8.2k (anything from 5k-10k is ok) resitor. Make sure the resistor has a very small body -- either a 1/8W or 1/16W power rating should be small enough. The jack is often referred to as a PJ301BM though naming differs depending on supplier -- it has a metal body & should visually match the other jacks on JF.
![materials](https://github.com/whimsicalraps/whimsical-wiki/blob/master/jf-run-materials.png)

Next you'll need to clip the Switch pin of the new jack with edge cutters:
![clip the jack](https://github.com/whimsicalraps/whimsical-wiki/blob/master/jf-run-clip.png)

![clipped switch pin](https://github.com/whimsicalraps/whimsical-wiki/blob/master/jf-run-clipped.png)

Form the leads of the resistor as in the following image, then clip one end so it protrudes around 5mm (1/4").
![formed resistor leads](https://github.com/whimsicalraps/whimsical-wiki/blob/master/jf-run-resistor.png)

Now position the jack with the Switch pin facing toward the workbench, as you need to add some solder onto the clipped Switch contact. I like to rest the jack in the opening of a pair of pliers as it makes the access easier (see pictured). Also add a small amount of solder to the end of the short leg of the resistor. Remember -- this resistor is becoming the new Switch leg of the jack, so the piece we clipped off previously is being replaced by the resistor.
![tin the parts](https://github.com/whimsicalraps/whimsical-wiki/blob/master/jf-run-tinned.png)

Then hold the long leg of the resistor to position the short leg inside the jack where you tinned the jack. Make sure the resistor isn't too high or too low, but sits right at the bottom edge of the metal on the jack. It can take some time to find the best placement, and you may need to modify the bends in the resistor leg so that it all comes together nicely.

Now reach in with you soldering iron and heat up the solder on the jack, waiting for the parts to come together. Make sure you hold the resistor steady so the solder joint can solidify properly after removing the the iron.

![attached](https://github.com/whimsicalraps/whimsical-wiki/blob/master/jf-run-attached.png)

Honestly you can do much better than I did in the above image! Note how the left-edge of my resistor is a little too low which will cause the new jack to sit too high once reassembled.

Finally, it's *very* important to mark the jack as being upgraded. We use these fun high-hell emoji stickers. You might think you'll never part ways with the module, but it's greatly appreciated for you to signify to the world that the upgrade has been performed. No need to print out your own emoji stickers, but simply using a permanent marker to draw a high-heel (or other fun shape) on the RUN jack will let people know that it has been upgraded. We recommend doing this *after* soldering in the jack as you don't need to think about which side the sticker goes on.

![emoji sticker](https://github.com/whimsicalraps/whimsical-wiki/blob/master/jf-run-complete.png)

When installing, be especially careful that the resistor legs aren't touching any of the metal parts of the jack. Once you have the jack in place, it's recommended to solder only the resistor leg, then measure the resistance from that leg to the Tip (the top-most pin of the jack) for the correct resistance (5k-10k). Once confirmed, solder the other 3 legs and check the resistance again. If the resistance is not in the 5k-10k range, then something has gone wrong and you'll need to start again.