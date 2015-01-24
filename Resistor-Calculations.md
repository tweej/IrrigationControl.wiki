This wiki page shows the derivation of the value of the resistors used in this project, with the exception of the two in the voltage detection circuit which will soon have its own wiki page.

This project uses two different types of relays to control AC loads. The relays require different DC control signals to operate. Resistors are used to obtain the correct control currents for each relay given the DC power supplies available. If you would like to know more about the relays and how they were chosen, check out the [Relay Selection wiki page](https://github.com/tweej/IrrigationControl/wiki/Relay-Selection).

The AQH2213 and ALF1T05 require operating currents of 20 mA and 180 mA respectively. The solid state AQH2213 device uses an internal LED and optocoupler to turn the relay on and off, which explains its lower current requirement of 20 mA. The mechanical ALF1T05 device instead uses an electromagnetic coil to actuate its internal contacts, which explains its much higher current requirement of 180 mA.

Both of these current requirements are higher than what a GPIO pin on the BeagleBone Black can safely supply (4-6 mA). Discrete NPN bipolar junction transistors are used to achieve current gain, and supply the required current to the relays when signaled by a GPIO. The transistors are operated in [saturation mode](https://learn.sparkfun.com/tutorials/transistors/operation-modes), and four of them reside in a single [Fairchild MMPQ2222A](http://www.digikey.com/product-detail/en/MMPQ2222A/MMPQ2222ACT-ND/458989) IC.

The control lines of the solid state relays are connected through current limiting resistors to a single 5 VDC VDD line of the BeagleBone black, which can supply at most 1000 mA of current and is sufficient for all of the relays. Note that the BeagleBone black will probably require an external 5V power supply to achieve that maximum current rating; power over USB will probably not suffice. The control line of the mechanical relay does not require a current limiting resistor, as the magnetic coil has a resistance which limits the current draw to 180 mA when supplied with 5V.

The [Fairchild MMPQ2222A datasheet](https://www.fairchildsemi.com/datasheets/FF/FFB2222A.pdf) has a table which shows VCESAT vs collector current. At 20mA this voltage is ~0.05V, and at 180mA this voltage is ~0.15V. These values are so low that I will assume they are 0. Calculation of the values of the current limiting resistors is then:

<img src="https://cloud.githubusercontent.com/assets/8267265/5888050/1d0339ea-a3be-11e4-91b9-619d30fed47a.png" />

If VCE is assumed to be 0 V, and the forward voltage of the LED in the AQH2213 is 1.255 V per its [datasheet](http://www3.panasonic.biz/ac/e_download/control/relay/power/catalog/mech_eng_lf.pdf) (The average of the typical (1.21V) and maximum (1.3V) values) then the voltage drop across the resistor will be 3.745 V. Ohms law say the resistor must have a value of 187 ohms to achieve a current of 20 mA.

All that's left is to set the appropriate current on the base terminal of the transistors. 3.3 VDC control signals from the BeagleBone Black are connected to the base terminals of each of the four transistors, and current limiting is achieved again with a current limiting resistor. Using values from the datasheets we arrive at values of 2 kohm for the pump transistor, and 32.25 kohm for the SSR transistors:

<p align="center">
  <a href="https://cloud.githubusercontent.com/assets/8267265/5888049/1cfbb80a-a3be-11e4-8d15-eff9f2f43c57.jpg"><img src="https://cloud.githubusercontent.com/assets/8267265/5888048/1cf2efb8-a3be-11e4-9865-860be94a4d70.jpg"/></a>
</p>

Resistors with 10 times the values of these RBs are used as pulldown resistors; they conduct negligible current during the on state, and ensure a voltage of 0V in the off state. [Here](http://www.electronics-tutorials.ws/transistor/tran_4.html) is a good tutorial on using transistors as switches.