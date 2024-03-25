# Software
![uml missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/uCSoftware/UML.png)
stand 25.3.24

# Hardware
#### Prozessor
Als Mikrokontroller wurde sich für den Rp2040 entschieden, bekannt von dem Raspberry pico.
#### Up/down Link
Ein W5500 Ethernet Chip handelt den lan link zur Groundstation.
#### Heating
Die Heizelemete werden an die Batteryspannung angeschlossen.
In Serie zu ihnen liegen PROFET smart switches, die per PWM modulation gepowert sind.
Sie schalten langsamer als richtige MOSFETs, aber sie begrenzen im Falle eines Kurzschlusses den Strom auf 200mA und gehen dadurch nicht kaputt.
Zur Redudanz verwene ich zusätzlich noch eine weitere PTC sicherung pro Heizelement.
#### Power
Die ca.30V der Battery werden per Buck converter zu 6V runtergeregelt und diese dann per LDO regulators zu 3V3 und 5V gewandelt.

## Circuit diagram
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-1.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-2.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-3.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-4.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-5.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-6.png)
![-circuit diagramm missing](https://github.com/EggiEl/SpiCy-BEXUS/blob/main/documentation/pictures_for_wiki/ucHardware/pictures/Motherboard_V4_25_3_24-7.png)
stand 25.3.2024