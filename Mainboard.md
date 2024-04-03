# Software
All code running on the Microcontroller is written in C/C++.
Currently i am using the arduino ide with pico arduino packages, but i am planning to change to pico SDK for reliability purposes.
### Multithreading
The Rp2040 has 2 cores, so the load will be splitted after some performance testing.
### Temperature Probes
You are able to switch between the 6 temperature probes trough a multiplexer.
After selecting the right one, it is connected to Vcc and a grounded resistor. The Voltage between those changes with the temperature of the probe and is read in trough a ADC pin and converted in a temperature value.
#### Oxygen Probes

#### Up/Downlink
The up/downling is provided via BEXUS.
Our project is using the payload as client and the groundstation as server.
The client stays connected and will periodically send data down or recieve command from the groundstation.
All data from the payload will be save in a struct named packet.

```
struct packet {  // struct_format L L 6L 6f 6f 6i i f 2i 80s
  unsigned long id = 0;
  unsigned long timestampPacket = 0;

  unsigned long timestampOxy[6] = { 0 };

  float oxigen[6] = { 0.0f };
  float tempTube[6] = { 0.0f };

  int heaterPWM[6] = { 0 };
  int error = 0;

  float tempCpu = analogReadTemp(3.3f);
  unsigned long power[2] = { 0 };

  char info[80] = { 0 };
};
```
Every packet has an individual id and timestamp.
These are followed by some sensor data.
Power is the voltage and current of the battery.
The char info[80] will save errors and infos about the programms running on the microcontroller as well as return values of the commands.

#### Commands
ommands can be used from the groundstation to read or change data on the payload.
This is the typical Syntax:
```
type/value:||char      | char      | char      | ":"       | char[16] | "\r" |
function:  ||Command_A | Command_B | Command_C | Seperator | Param    | end
```

* Status:
```
type/value:||'s'       | 'r'       | 'o'       | ":"       | NoParm   | "\r" |
function:  ||Command_A | Command_B | Command_C | Seperator | Param    | end
```
returns
```
Returns:|| 'sro' | uint32_t status |  "\r" |
```
uint32_t status is a  a 32bit integer which can be decoded to read out the status of the Module.
```
function:  ||default 1 |sd init check | sd struct write check| sd struct read check |      cableTest     | TCP setup Check | HeaterTestAuto  |
pos of bit:||     31        30                  29                      28                      27                   26            25-19
```
PID:
Disable:

#### PID Controller
## UML Diagramm
![uml missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/uCSoftware/UML.png)
stand 25.3.24

# Hardware
### Prozessor

### Up/down Link
Ein W5500 Ethernet Chip handelt den lan link zur Groundstation.
### Heating
Die Heizelemete werden an die Batteryspannung angeschlossen.
In Serie zu ihnen liegen PROFET smart switches, die per PWM modulation gepowert sind.
Sie schalten langsamer als richtige MOSFETs, aber sie begrenzen im Falle eines Kurzschlusses den Strom auf 200mA und gehen dadurch nicht kaputt.
Zur Redudanz verwene ich zusätzlich noch eine weitere PTC sicherung pro Heizelement.
### Power
Die ca.30V der Battery werden per Buck converter zu 6V runtergeregelt und diese dann per LDO regulators zu 3V3 und 5V gewandelt.
![diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation\pictures_for_wiki\ucHardware\umlPowerTrain.png)
### Temperature Probes
Hier verwebed ich NTC probes. Über einen Mutiplexer kann man mit nur einem ADC Anschluss bis zu 6 Proben auslesen.
Eine Opamp Schaltung verstärkt die über den Spannungsteiler gewonne Spannung um den ADC berreich optimal zu nutzen.
### Oxygen Probes
Hier haben wir 2 Optionen:
- die Atlas liquid oxigen probes mit I2C protokoll, die einfacher zu implemetieren sind aber keine interen Temperatursensoren haben.
- die Pre Saints proben, die über RS-486 communizieren weshalb die Kommunikation deutlich komplexer ausfällt. Sie besitze interene Temperature probes, sind aber auch deutlich teurer
Hardware für beide Protokolle sind verbaut, ein Wechsel ist jederzeit möglich.

## Circuit diagramms
Mit rotem X durchgestrichene Elemente sind nicht auf der Platine und nur zur Vollständigkeit/ dem Verständnis wegen eingezeichnet.
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-1.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-2.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-3.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-4.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-5.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-6.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-7.png)
stand 25.3.2024