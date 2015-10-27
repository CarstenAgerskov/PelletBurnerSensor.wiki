Pellet Burner Monitor using MySensors and OpenHAB

This project monitors a Pellet Burner using Arduino with MySensors, MQTT and OpenHab.
Alarms are sent to smartphones or PC's using Pushover. In the OpenHAB control panel, it is possible to see the Pellet Burner status, and if any alarms are present. Furthermore, the last startup time and run time of the pellet burner is shown. OpenHAB shows a graphical representation of the run state as well.

<a href="url"><img src="https://raw.githubusercontent.com/wiki/CarstenAgerskov/PelletBurnerSensor/Images/Burner.jpg" align="left" width="200" ></a>
<a href="url"><img src="https://raw.githubusercontent.com/wiki/CarstenAgerskov/PelletBurnerSensor/Images/Screenshot.png" align="center" width="200" ></a>

<a href="url"><img src="https://raw.githubusercontent.com/wiki/CarstenAgerskov/PelletBurnerSensor/Images/chart.png" align="left" width="600" ></a>


<br>
The project aims at an non-invasive approach to monitor of the pellet burner control panel. I use photoresistors in a 3D printed fixture, mounted in front the pellet burner control panel, to monitor the state of the LEDs. The burner control panel has a dedicated alarm output, that is used.

This wiki contains the following sections:
* [3D printed fixture](3D-printed-fixture)
* [Arduino code](Arduino-code)
* [Wiring of the Arduino](Wiring-of-the-Arduino)
* [OpenHAB Configuration](OpenHAB-Configuration)

