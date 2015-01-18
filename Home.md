![Image of the IrrigationControl PCB mounted on a BeagleBone Black.](https://cloud.githubusercontent.com/assets/8267265/5792963/e9dcfe3e-9efe-11e4-98b2-ec1824b38dcc.jpg)

Welcome to the IrrigationControl wiki!

If you are interested in building this project yourself, please read the overview of the design on this page, and then reference the [Bill of Materials](https://github.com/tweej/IrrigationControl/wiki/Bill-of-Materials) wiki page for a list of all the necessary components and quantities.

***

This project includes the Eagle design files for a PCB. The PCB houses and connects components that serve as the electrical interface between a logic controller and the electrical equipment that runs my automated garden watering system. The electrical equipment to be controlled includes:

* Three [3/4" FPT Orbit water valves](https://www.orbitonline.com/products/sprinkler-systems/valves/plastic-valves/automatic-inline/34fpt-auto-inline-valve-without-flow-control)
* A [Wayne PLS100 water pump](https://www.waynepumps.com/product-selector/lawn-pumps-portable/pls100)
* A homemade water level sensor constructed of a [reed switch](http://www.digikey.com/product-detail/en/59170-1-S-00-D/HE549CT-ND/1237243), two wine corks, two [ring magnets](http://www.rare-earth-magnets.com/p-31-nsn0615.aspx), two 0.25" x ~12", corrosion resistant, nonmagnetic, [silicon bronze rods](https://www.onlinemetals.com/merchant.cfm?pid=7819&step=4&showunits=inches&id=301&top_cat=850), and a small ziptie.

According to coarse measurements with a kill-a-watt, each of the three water valves operates on 50/60Hz 28VAC @ 215 mA. (This agrees with [Orbit's published rating](https://www.orbitonline.com/site_files/manuals/Inline%20Sprinkler%20Valve%20Specification.pdf) of 24 VAC @ 0.19 A) They are each turned on and off independently with their own [_zero-cross_ solid state relay](http://www.digikey.com/product-detail/en/AQH2213/255-1530-5-ND/570668). I obtained the power supply for the solenoids when I bought a ~$20 Orbit Sprinkler Controller (model 27954 - WT2X) from Lowes before I implemented this project.

The water pump operates on 60Hz 120VAC @ 9.0A according to the sticker on its side, and is turned on and off with a [250VAC, 20A mechanical relay](http://www.digikey.com/product-detail/en/ALF1T05/255-3653-ND/645560), which has one side connected to mains power, and the other to a GFCI outlet installed outdoors near my rain barrels.

As all four of the loads are highly inductive, all four relays are protected from overvoltages due to [inductive kickback](http://lmgtfy.com/?q=inductive+kickback) with one or more varistors.

The PCB also includes a voltage detection circuit for the switched side of the mechanical relay (a [half wave rectifier](http://en.wikipedia.org/wiki/Rectifier#Half-wave_rectification), a 47 uF capacitor, and an [optocoupler](http://www.digikey.com/product-detail/en/LTV-816S/160-1361-5-ND/385831)) This is indented to detect the condition where the mechanical relay is driven to its off state, but voltage is still reaching the switched side of the relay. This can occur due to contact welding inside the relay, due to arcing. The varistors surrounding the pump relay are intended to reduce or eliminate arcing that would cause contact welding.

5 VDC power is required to suplly all of the relays. 250 milliamps should be sufficient for this purpose.

**3.3 VDC control signals operate the [transistors which control the relays](https://www.fairchildsemi.com/datasheets/MM/MMPQ2222A.pdf).**  
The 3.3 VDC signal controlling the pump relay is required to supply less than 1.5 mA. The 3.3 VDC signals controlling the solenoid relays are _each_ required to supply about 100 uA.

The PCB is designed to mount on top of a [BeagleBoard Black](http://beagleboard.org/BLACK) (BBB). Through holes connected to the ground plane are positioned such that screws and standoffs can be used to mount the two boards together. A photo of this configuration can be found at the top of this Wiki! The standoffs pictured are about 15mm, which is slightly too short. Notice that the hot pin of the 120 VAC connection is extremely close to the housing of the RJ-45 port of the BBB. While I cut off this pin on the [120 VAC wire-to-board connector](http://www.digikey.com/product-search/en?KeyWords=OSTT7030150&WT.z_header=search_go) before I soldered it (it is not connected to anything else on the PCB), 18mm-20mm standoffs are more appropriate and I have installed longer standoffs since the taking of that photo.
