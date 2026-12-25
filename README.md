# Blinky-Star
Blinky Star is my first ever PCB project! It's a 555 timerbased LED chaser, designed in the shape of a shooting star because stars are cool and so are hardware projects.

The project follows Hack Club Blueprint's BlinkyEDA starter guide, with my own custom PCB outline and silkscreen artwork.

# its features 
<ul>
  <li> Shooting stars shaped pcb chaser w 10 leds</li>
  <li>NE555 timer IC for generating pulses</li>
  <li>Uses CD4017 for controllingthe led sequence</li>
  <li>Silkscreen artwork draw by me + my signature </li>
</ul>

# Why i made this project
<ul>
  <li>I wanted to learn hardware </li>
<li>It looks cool</li>
<li>Hardware is very auraful</li>
</ul>

# PCB DESIGN 
The PCB was designed and routed using EasyEDA std .

I started with the schematic,placing the components and connecting them accoridng to the circuit and blueprint guide. once the schematic was ready , I converted it to a pcb layout and arranged the components to my liking .I did the routing and for the board outline , I drew a shooting star design, converted the PNG into a DXF file and imported that to create the shape. 

For the silkscreen artwork I also added lil stars and added my signature . I drew this whimsy shooting star that was added too.

# final PCB

<img width="1920" height="1360" alt="52caa9452ee66dee" src="https://github.com/user-attachments/assets/cc6f3200-3d0d-4f41-bc55-ab5ee149c92b" />

# 3D Preview
<img width="1177" height="701" alt="Screenshot_20261224_020916_Chrome" src="https://github.com/user-attachments/assets/1e1033f3-ba30-4f4a-bba6-83e261b11add" />
<img width="1153" height="630" alt="Screenshot_20261224_020934_Chrome" src="https://github.com/user-attachments/assets/81ca86d6-216c-4d27-b4be-9e9561fa7eda" />

# BOM
|A  |B       |C                   |D                                                 |E                                  |F    |G                 |H             |I            |J       |K       |L           |M          |
|---|--------|--------------------|--------------------------------------------------|-----------------------------------|-----|------------------|--------------|-------------|--------|--------|------------|-----------|
|No.|Quantity|Comment             |Designator                                        |Footprint                          |Value|Manufacturer Part |Manufacturer  |Supplier Part|Supplier|Category|JLCPCB Price|Total Price|
|1  |1       |1uF                 |C1                                                |CAP-TH_BD5.0-P2.00-D0.8-FD         |     |KF010M050C110A    |CapXon(丰宾)    |C62934       |LCSC    |        |0.0417      |           |
|2  |1       |10nF                |C2                                                |CAP-TH_L8.0-W4.0-P5.00-D1.2        |     |N09F1B103MN0B0S0N0|STE(松田)       |C249157      |LCSC    |        |0.0398      |           |
|3  |1       |PZ254V-11-02P       |H1                                                |HDR-TH_2P-P2.54-V-M                |     |PZ254V-11-02P     |XFCN(兴飞)      |C492401      |LCSC    |        |0.0168      |           |
|4  |10      |XL-502UWC           |LED1,LED2,LED3,LED4,LED5,LED6,LED7,LED8,LED9,LED10|LED-TH_BD5.9-P2.54-RD_WHITE        |     |XL-502UWC         |XINGLIGHT(成兴光)|C2895480     |LCSC    |        |0.0336      |           |
|5  |1       |Header-Male-2.54_1x1|P1                                                |HDR-TH_1P-P2.54-V-M                |     |2.54-1*1P针        |BOOMELE(博穆精密) |C81276       |LCSC    |        |0.0123      |           |
|6  |1       |1kΩ                 |R1                                                |RES-TH_BD2.3-L6.5-P10.50-D0.5      |     |MF1/4W-1KΩ±1%T52  |华星机电          |C713997      |LCSC    |        |0.0079      |           |
|7  |1       |470Ω                |R2                                                |RES-TH_BD2.2-L6.5-P10.50-D0.6      |     |MFR0W4F4700A50    |UNI-ROYAL(厚声) |C58592       |LCSC    |        |0.0121      |           |
|8  |1       |50kΩ                |R3                                                |RES-ADJ-TH_3P-L9.5-W4.85-P2.50-BL-L|     |3296X-1-503       |BOCHEN(博晨)    |C118912      |LCSC    |        |0.1946      |           |
|9  |1       |100kHz              |U2                                                |DIP-8_L9.8-W6.6-P2.54-LS7.6-BL     |     |NE555P            |TI(德州仪器)      |C46749       |LCSC    |        |0.2463      |           |
|10 |1       |CD4017BCN           |U3                                                |DIP16                              |     |                  |              |             |        |        |            |           |
|11 |        |                    |                                                  |                                   |     |                  |              |             |        |        |            |           |
|   |        |                    |                                                  |                                   |     |                  |              |             |        |        |            |           |



# Credits 
Hackclub Blueprint blinkyeda guide : https://blueprint.hackclub.com/starter-projects/blinkyeda
