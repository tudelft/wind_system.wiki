# Low-Speed Multi-Fan Wind System

We present here, a low-speed multi-fan wind system dedicated to MAVs testing. The system consists of an array of 135 axial fans that occupy a space of 1.2 x 0.75 meters, for a total wind surface of 0.9m^2.  

<img src="https://github.com/tudelft/mavlab/blob/master/photos/wind_system/wind_system_flapper.jpg" width="60%" >

# Working Principle and Design

The system is divided into 15 modules, where each module comprises 9 fans along with an independent control unit, a low-power CMOS 8-bit microcontroller based on the AVR Arduino Mega architecture. The 4-wire fans offer a pulse width modulation (PWM) based control and access to a tachometer reading. All modules are equipped with an Ethernet port in order to allow connection to a network switch. Next in the line is Raspberry Pi 4B (RPi), which collects and sends data periodically through the UDP protocol. A simple Python script allows to set a certain PWM signal, read RPM of each fan and set preprogrammed functions for oscillating wind airstreams at various frequencies and RPMs ranging from 0-3600. The hardware architecture is shown below.

|<img src="https://github.com/tudelft/mavlab/blob/master/photos/wind_system/system_architecture.png" width="60%" >| 
|:--:| 
| *General overview of the hardware architecture of our wind system. Each wind module consists of 9 fans controlled by an Arduino Mega microcontroller via PWM signals. All modules are controlled by a script running on the Raspberry Pi 4 board via a UDP protocol established over an Ethernet network. The user can define and change the parameters of the wind generation from a host machine connected to the Raspberry Pi via a standard WiFi protocol.*|

The electrical components like power supplies, fuses, network switch and RPi are mounted on a DIN rail. The entire system is designed to be powered from a non-industrial power outlet (12V/500W at full-load operation). The enclosure of the fan was designed in `Autodesk Professional' and constructed using aluminium profiles, metal sheets, HPL (High Pressure Laminate) plates. The system is modular and allows to simply access, remove or replace sections of 9 fans mounted on a box-like frame, driven by telescopic guides. The enclosure placed on a set of sturdy wheels makes it a mobile unit that is easily transportable.
# Quick start in the RPi
**Step 1:** Currently (as of Oct 2023), four pre-programmed modes are provided for generating different kinds of wind needed for testing, i.e. ``toggle``(for alternating between two wind intensities to generate gust-like winds), ``step``, ``continuous``, ``step_increase``. Choose one of the modes in ``wind_system/Server/server_gui.py`` and comment out the others\
e.g. To generate continuous wind:
```python
#root.after(0, toggle)
#root.after(0, step)
root.after(0, continuous)
#root.after(0,step_increase)
```

**Step 2:** Configure the needed wind intensity in one of the four pre-programmed functions. Use a value between 0 to 1023.\
e.g.: To generate continuous wind at 30% PWM duty cycle:
```python
def continuous():
    throttle(300)
    root.after(20000,continuous)
```

# Housekeeping rules (For internal use at TU Delft Cyberzoo)
1. It's advised to have 2 people move the fan system together carefully.
2. Plug into a power socket that has more than 10A current protection. **Never power the system from a power extension chord.**
3. Use the wireless mouse and keyboard set stored on the shelf near the hallway.
4. **ALWAYS protect your drone so it does NOT crash into the fan system**, especially for people who do not work with flapping wing drones.
5. If you are temporarily debugging something and the fan system is idle, put a protection screen in front of the fans and store the system temporarily along the side of Cyberzoo, so others can test their drones.
6. ALWAYS bring the fan system back to the Cyberzoo storage area, and put the wireless mouse & keyboard back on the shelf.
7. You are welcome to update the software, but please do not touch any wiring without notifying the person maintaining the system (Currently Sunyi Wang)

# Scientific Papers

* [An Experimental Study of Wind Resistance and Power Consumption in MAVs with a Low-Speed Multi-Fan Wind System](https://arxiv.org/pdf/2202.06723.pdf)
* [Flying into the wind: A Flapping wing MAV that exploits wing kinematic asymmetries to passively steer into the direction of incoming airflow](https://www.frontiersin.org/articles/10.3389/frobt.2022.820363/abstract)
* [Battle the Wind: Improving Flight Stability of a Flapping Wing Micro Air Vehicle Under Wind Disturbance With Onboard Thermistor-Based Airflow Sensing](https://ieeexplore.ieee.org/document/9829282)
* [Embodied airflow sensing for improved in-gust flight of flapping wing MAVs](https://www.frontiersin.org/articles/10.3389/frobt.2022.1060933/full)