The water pump can be damaged if operated without being primed, or provided with water to pump. In order to avoid the condition where the pump would be powered on with no water available in the rain barrels, I created a simple, digital (two-state) homemade, water level sensor after finding myself lacking confidence in the simplicity and durability (including long-term resistance to corrosion) of various water level sensors I found on the web.

It is constructed of:
* A [reed switch](http://www.digikey.com/product-detail/en/59170-1-S-00-D/HE549CT-ND/1237243)
* Spare 18/3 sprinkler cable
* Two wine corks (Real cork seems to be slightly more buoyant than the synthetic stuff)
* Two [ring magnets](http://www.rare-earth-magnets.com/p-31-nsn0615.aspx)
* Two 0.25" x ~12", corrosion resistant, nonmagnetic, [silicon bronze rods](https://www.onlinemetals.com/merchant.cfm?pid=7819&step=4&showunits=inches&id=301&top_cat=850)
* A spare ~12" x ~12" clay paver brick
* A small ziptie
* Some heat shrink

## Photos
<p align="center">
  <a href="https://cloud.githubusercontent.com/assets/8267265/5867707/9be6e2ea-a26d-11e4-89bb-1e78c1a06605.jpg"><img src="https://cloud.githubusercontent.com/assets/8267265/5867758/1981a05a-a26e-11e4-8afd-38434ed473b1.jpg"/></a>
<a href="https://cloud.githubusercontent.com/assets/8267265/5867710/9bf676ce-a26d-11e4-89e1-b05a67b8d97e.jpg"><img src="https://cloud.githubusercontent.com/assets/8267265/5868290/4c549198-a275-11e4-9170-3dfd9652e57a.jpg"/></a>
<br>
<a href="https://cloud.githubusercontent.com/assets/8267265/5867708/9bf001fe-a26d-11e4-96a1-d3304f1c57da.jpg"><img src="https://cloud.githubusercontent.com/assets/8267265/5868276/2f616214-a275-11e4-8150-19e680a7f32f.jpg"/></a>
<a href="https://cloud.githubusercontent.com/assets/8267265/5867709/9bf608c4-a26d-11e4-9925-eaabc8b80757.jpg"><img src="https://cloud.githubusercontent.com/assets/8267265/5868308/85e81c18-a275-11e4-80ac-ec327308241f.jpg"/></a>
</p>



## Principle of Operation
It is only necessary to know if the water level in the rain barrels is too low. This condition is detected by the presence of the magnetic field of the cork-magnet assembly by a reed switch installed at the desired height of detection. The cork-magnet assembly is less dense than water, and will float along its silicon bronze guiderod near the surface of the water in the rain barrel. When the water level is higher than the height of the guiderod, the cork-magnet assembly is prevented from floating off of its guiderod by a small ziptie, and will be completely submerged. As the water level descends, the cork-magnet assembly will descend its guiderod until the assembly rests on the paver brick at the bottom of the rain barrel as pictured above. The reed switch should be installed on the adjacent rod at the height of the magnets when the assembly rests on the brick.

A low voltage (3.3 VDC in my case) is applied to one end of the reed switch via the sprinkler cable. The normally-open reed switch will short in the presence of a magnetic field of sufficient strength, which will allow detection of the applied voltage. 0 V = the water level is fine. 3.3 V = turn off the pump because the water level is too low. Note that the PCB does not have a pulldown resistor connected to the HVD line. The PCB is intended for use with a BeagleBone Black, which has internal pullup and pulldown resistors. If the PCB and this water level sensor are used with something else that does not have an internal pulldown resistor, the voltage at HVD will be floating when the reed switch is not shorted.


## Directions
##### Guiderods
First, two ~0.25" holes spaced about 2 cork diameters apart were drilled with a masonry bit through the clay brick to allow insertion of the silicon bronze rods. It is possible to space the rods too closely, which will result in the reed switch detecting the magnetic field when the cork-magnet assembly is slightly _above_ the height of the reed switch. To one rod, one end of the sprinkler cable was electrical-taped at two points for stress relief and was wire-stripped in preparation for the installation of the reed switch.

##### Reed Switch
The reed switch was then soldered to two wires on the end of the sprinkler cable taped to the rod, whose lengths were cut so that they differed by about the length of the reed switch IC. (Note: Do ***not*** attempt to use a glass reed switch! It will surely break!) Two of the 4 wires in the 18/3 cable are unused, and can be cut to the same length as the cable insulation. Then, heatshrink which was pre-installed before the soldering job, was shrunk around the IC and most of the exposed copper wire. Another larger piece of heat shrink was applied to the the end of the sprinkler cable, sealing the remaining exposed bits of IC and metal. If necessary, the sprinkler cable can be readjusted for height after soldering on the reed switch. The orientation of the reed switch should be vertical, but its angle with respect to the second rod is not too critical as long as the distance is right, and two magnets are used.

##### Cork-Magnet Assembly
After drilling out the center, a little less than one cork is required to float one magnet. Two magnets require about two corks. I used a drill press and a 0.25" drill bit to put holes in the center of my corks, and then enlarged them with a round file until I felt no resistance sliding them on a 0.25" rod.

Unless the water level height at which it is desired to have the sensor activate is the same as the top of the paver brick, it will be necessary to stop the descent of the magnets as soon as they reach the height of the reed switch, which will be before they rest upon the top of the paver brick. This could be accomplished with the installation of standoffs or shims around the base of the rod. This was my original approach; I used several layers of 1" square, ~1/16" thick pieces of rubber glued together for this purpose. Eventually I figured out that I could sandwich the magnets between two corks, with one of the corks cut to the appropriate height for the reed switch. This configuration is pictured above.

One magnet is glued to each cork. They are bonded with [Scotch Maximum Strength Adhesive](http://www.scotchbrand.com/wps/portal/3M/en_US/ScotchBrand/Scotch/Products/Catalog/~/Scotch-Maximum-Strength-Adhesive?N=4335+5584746+3294602912&rt=rud), which is great stuff. Adhesive was applied to the cork, and a magnet was placed on a steel C clamp. The cork was continually centered and finally pressed into the magnet as the C clamp was screwed in. Leaving it clamped overnight resulted in an extremely solid bond.

Make sure to file and test the corks before you glue on the magnets. :)