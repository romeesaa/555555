# blinky-board
a  simple pcb board that has LEDS on it. will need to write the firmware to actually make it work but i essentially followed the blinky starter project guide since this is my second ever electronics project and second time designing a pcb board (so proud yay) 

the guide I used: https://blueprint.hackclub.com/starter-projects/blinky 

# the final look
<img width="755" height="482" alt="image" src="https://github.com/user-attachments/assets/c209359b-cfdd-4ec9-a433-bc0faad134fb" />

# the struggles
1) random DRC errors that caused me to change the shape of my pcb board
2) routing (took me some time to figure out u can use two layers but we ball)
3) showing a cute shape and (whatever changed it anyways)
4) trying to import the foot prints (i am stupid)
5) connecting the schematic (grateful that i got no errors this time)

<img width="726" height="821" alt="image" src="https://github.com/user-attachments/assets/217050d2-6a30-4d0c-95f1-505ea8c94d16" />

the shape before i got lazy and gave up because of the errors
:( 

<img width="855" height="724" alt="image" src="https://github.com/user-attachments/assets/1fbd7478-5e7e-40b7-9443-b7cc5fd33a55" />

the schematic 
<img width="847" height="736" alt="image" src="https://github.com/user-attachments/assets/73464592-602d-44fb-b56e-14aaef8834b1" />

the pcb routing (idk whats this called yet..)

<img width="633" height="450" alt="image" src="https://github.com/user-attachments/assets/18a6e07d-bae2-4e7d-8090-610c78957b20" />

an easter egg :

<img width="63" height="57" alt="image" src="https://github.com/user-attachments/assets/c61ea111-c9c5-44f3-8a72-9805b9095dbc" />

# zine
<img width="580" height="726" alt="image" src="https://github.com/user-attachments/assets/8a6ae03c-8887-4dfc-82b5-c1338819da42" />

## Bill of Materials (BOM)

| Reference | Qty | Value | Footprint | Datasheet | Cost (PKR) | Vendor Link |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: |
| **C1** | 1 | 0.01 µF | `Capacitor_THT:CP_Radial_D5.0mm_P2.00mm` | - | 3.3 | [Multan Electronics](https://multanelectronics.com/?s=10nF%20103%20ceramic%20capacitor&post_type=product) |
| **C2** | 1 | 1 µF | `Capacitor_THT:C_Disc_D7.5mm_W2.5mm_P5.00mm` | - | 40 | [Multan Electronics](https://multanelectronics.com/shop/electrolytic-capacitors-of-different-values-in-pakistan/) |
| **D1–D5, D8–D12** | 10 | LED | `LED_THT:LED_D3.0mm` | - | 30 | [Electronation](https://electronation.pk/shop/common-components/diodes/5mm-led-diffused-led-light-emitting-diode/) |
| **J1** | 1 | Conn_01x02_Socket | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | - | 150 | [Multan Electronics](https://multanelectronics.com/shop/hd515-bent-screw-terminal-pcb-mount-right-angle-connector/) |
| **J2** | 1 | Conn_01x01_Socket | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Horizontal` | - | 150 | [Multan Electronics](https://multanelectronics.com/shop/hd515-bent-screw-terminal-pcb-mount-right-angle-connector/) |
| **R1** | 1 | 1k Ω | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | - | 1 | [Multan Electronics](https://multanelectronics.com/shop/quarter-1-4-watt-resistors-general-purpose-resistors/) |
| **R2** | 1 | 470 Ω | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | - | 1 | [Multan Electronics](https://multanelectronics.com/shop/quarter-1-4-watt-resistors-general-purpose-resistors/) |
| **RV1** | 1 | 50k Ω | `Potentiometer_THT:Potentiometer_Vishay_T93YA_Vertical` | - | 12 | [PakCircuit](https://pakcircuit.com/product/50k-potentiometer-pot) |
| **U1** | 1 | NE555P | `Package_DIP:DIP-8_W7.62mm` | [Datasheet](http://www.ti.com/lit/ds/symlink/ne555.pdf) | 25 | [Multan Electronics](https://multanelectronics.com/shop/ne555-555-timer-ic/) |
| **U3** | 1 | 4017 | `namr:N16` | [Datasheet](http://www.intersil.com/content/dam/Intersil/documents/cd40/cd4017bms-22bms.pdf) | 100 | [Multan Electronics](https://multanelectronics.com/shop/cd-4017-ic-decade-counter/) |

### Cost Summary

| Item | Cost (PKR) | Cost (USD) |
| :--- | :---: | :---: |
| **Total Parts** | ~512.3 PKR | ~$1.85 |
| **PCB Fabrication** | 2,000 – 4,000 PKR | $7.24 – $14.48 |
| **Shipping** | 500 – 1,000 PKR | $1.61 – $3.62 |
| **Estimated Total** | **~3,012 – 5,512 PKR** | **~$20.00** |

