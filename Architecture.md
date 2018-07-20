This is a stub for our architecture page. The HW architecture is below. The SW architecture is really TBD at this point, but parts of the stack below are SW related. Here is the tentative architecture stack:

```
             --------------
             |  Tracker   |
             --------------
             | Azure/AWS  |
             --------------
                  | TCP/IP
             --------------
             |   Agent    |
             --------------
             |   Linux    |
             --------------
             | Pine Board |
             --------------
             | WLAN | PIO |
             --------------
                       | PIO-based, possibly serial
             ----------------------------------------
             |  Daughter Board |      MCU           |   
             ----------------------------------------
             |   PIO/I2C/SPI   |    FPGA Module     |
             ----------------------------------------
                               | PIO-based, possibly serial
--------------------------------------------------------------
|                Appliance Enclosure                         |
--------------------------------------------------------------
| Display | Camera | Speakers | Sensors | Relays | Solenoids |
--------------------------------------------------------------

```

Some not obvious terms explained here:
* Tracker - The backend cloud app which tracks vital statistics and generates appointments.
* Agent - The backend appliance app which interfaces with the tracker and updates the state of the appliance accordingly.
* Pine Board - An ARM64 microprocessor board capable of running an OS such as Linux
* Daughter Board - A PCBA with an FPGA and MCU connected to PIOS capable of driving the appliance and interfacing with the sensors.
* MCU - A microcontroller unit (possibly synthesized on the FPGA) which will implement the controller logic for the daughter board.
* Appliance Enclosure - The Box containing things such as fans, a camera, weight sensors, solenoids, a display, and speakers for interacting with the user.
