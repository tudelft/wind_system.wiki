# Low-Speed Multi-Fan Wind System

We present here, a low-speed multi-fan wind system dedicated to MAVs testing. The system consists of an array of 135 axial fans that occupy a space of 1.2 x 0.75 meters, for a total wind surface of 0.9m^2.  

|<img src="https://github.com/tudelft/mavlab/blob/master/photos/wind_system/wind_system_flapper.jpg" width="60%" >|
|:--:| 
| *
Open-source, open-hardware multi-fan wind system dedicated to MAVs testing. In front of the wind system we can see Flapper, a 100-gram bio-inspired flapping-wing MAV from company Flapper Drones.*|


# Working Principle and Design

The system is divided into 15 modules, where each module comprises 9 fans along with an independent control unit, a low-power CMOS 8-bit microcontroller based on the AVR Arduino Mega architecture. The 4-wire fans offer a pulse width modulation (PWM) based control and access to a tachometer reading. All modules are equipped with an Ethernet port in order to allow connection to a network switch. Next in the line is Raspberry Pi 4B (RPi), which collects and sends data periodically through the UDP protocol. A simple Python script allows to set a certain PWM signal, read RPM of each fan and set preprogrammed functions for oscillating wind airstreams at various frequencies and RPMs ranging from 0-3600. The hardware architecture is shown below.

|<img src="https://github.com/tudelft/mavlab/blob/master/photos/wind_system/system_architecture.png" width="60%" >| 
|:--:| 
| *General overview of the hardware architecture of our wind system. Each wind module consists of 9 fans controlled by an Arduino Mega microcontroller via PWM signals. All modules are controlled by a script running on the Raspberry Pi 4 board via a UDP protocol established over an Ethernet network. The user can define and change the parameters of the wind generation from a host machine connected to the Raspberry Pi via a standard WiFi protocol.*|

The electrical components like power supplies, fuses, network switch and RPi are mounted on a DIN rail. The entire system is designed to be powered from a non-industrial power outlet (12V/500W at full-load operation). The enclosure of the fan was designed in `Autodesk Professional' and constructed using aluminium profiles, metal sheets, HPL (High Pressure Laminate) plates. The system is modular and allows to simply access, remove or replace sections of 9 fans mounted on a box-like frame, driven by telescopic guides. The enclosure placed on a set of sturdy wheels makes it a mobile unit that is easily transportable.

# Scientific Papers

* [An Experimental Study of Wind Resistance and Power Consumption in MAVs with a Low-Speed Multi-Fan Wind System](https://arxiv.org/pdf/2202.06723.pdf)
* [Flying into the wind: A Flapping wing MAV that exploits wing kinematic asymmetries to passively steer into the direction of incoming airflow](https://www.frontiersin.org/articles/10.3389/frobt.2022.820363/abstract)