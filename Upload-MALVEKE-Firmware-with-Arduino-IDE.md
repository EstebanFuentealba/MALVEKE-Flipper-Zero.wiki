# Arduino IDE Setup
Follow this Instructions [Arduino IDE Setup](Arduino_IDE_Setup)


# Upload Firmware

To upload firmware with Arduino IDE, follow these steps:

1. First Clone repository `git clone https://github.com/EstebanFuentealba/MALVEKE-Flipper-Zero.git`

2. With Arduino IDE open file `MALVEKE-Flipper-Zero/esp32_marauder/esp32_marauder.ino`

3. Disconnect all modules from MALVEKE board (GPS, CC1101, and NRF modules), and remove the cartridge. Leave the board with nothing connected.

4. With MALVEKE board connected to the flipper, connect the Flipper Zero to your computer via USB.

5. On the Flipper Zero, navigate to the GPIO menu and select "USB-UART Bridge."
<img width="1090" alt="280918923-ae965dc3-fcab-49e8-9844-2489ae859534" src="https://github.com/EstebanFuentealba/MALVEKE-Flipper-Zero/assets/442927/6eb67925-aa86-4746-90c9-50588d3b3142">

6. In MALVEKE board press the "**BOOT**" button and while keeping it pressed, press the "**RESET**" button and Release both.

7. Configure Arduino IDE with this options:

![Captura_de_pantalla_2023-11-17_a_las_18 17 06](https://github.com/EstebanFuentealba/MALVEKE-Flipper-Zero/assets/442927/13bc4ae4-da58-4e5f-852d-6eb8f60f1e85)

8. In Arduino IDE, press '**Upload**' button and wait for all the data to be transferred.

<img width="675" alt="Captura de pantalla 2023-11-18 a la(s) 10 34 04" src="https://github.com/EstebanFuentealba/MALVEKE-Flipper-Zero/assets/442927/64b857dc-7260-4adf-8b36-6ff65cca70c3">

9. Reset MALVEKE board
