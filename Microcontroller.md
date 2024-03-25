# Software
Alles auf dem Microcontroller ist in C programmiert.
### Multithreading
Rp2040 hat 2 kerne, zwischen denen die Last aufgeteilt wird.
### Temperature Probes
Die 6 Proben werden durch einen Multiplexer angesteuert.
Die gerade verbundene Probe wird an per ADC ausgelesen -> diese Spanung dann in ein Temperaturwert umgerechnet.
#### Oxygen Probes

#### Up/Downlink
Dieser funktioniert über ein TCP server, den die Groundstation hostet.
Der Microcontroller verbindet sich zu demselben als Client.
Für den Up/downlink werden alle zu übertragenden Daten in das struct "package" gespeichert. 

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
Jedes package hat eine individuelle id und ein timestamp -> Zeitpunkt der Erstellung.
Alle andere Werte sind sebsterklärend.
Interessant hier ist noch das array info[80].
Hier werden Fehler und Anmerkungen und return Werte von upstream commands plaziert.
Mehr zu diesen unter Commands.

#### Commands
Commands können verwendet werden um daten zu überschreieben oder auszulesen.
Hier die allgemeine Syntax:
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
Als Mikrokontroller wurde sich für den Rp2040 entschieden, bekannt von dem Raspberry pico.
### Up/down Link
Ein W5500 Ethernet Chip handelt den lan link zur Groundstation.
### Heating
Die Heizelemete werden an die Batteryspannung angeschlossen.
In Serie zu ihnen liegen PROFET smart switches, die per PWM modulation gepowert sind.
Sie schalten langsamer als richtige MOSFETs, aber sie begrenzen im Falle eines Kurzschlusses den Strom auf 200mA und gehen dadurch nicht kaputt.
Zur Redudanz verwene ich zusätzlich noch eine weitere PTC sicherung pro Heizelement.
### Power
Die ca.30V der Battery werden per Buck converter zu 6V runtergeregelt und diese dann per LDO regulators zu 3V3 und 5V gewandelt.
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