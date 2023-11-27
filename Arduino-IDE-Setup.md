1. Install and open the the latest release of [Arduino IDE](https://www.arduino.cc/en/main/software)
2. In the Arduino IDE, go to File>Preferences
3. Add the following URLs to Additional Boards Manager URLs:

```
https://dl.espressif.com/dl/package_esp32_index.json
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json
```
4. Go to Tools>Board>Boards Manager, search for esp32 and install esp32 by Espressif Systems
  > - Make sure it is version 2.0.11

5. With any text editor, open `C:\Users\<USERNAME>\AppDate\Local\Arduino15\packages\esp32\hardware\esp32\2.0.11\platform.txt` or `~/Library/Arduino15/packages/esp32/hardware/esp32/2.0.11/platform.txt`
6. Add `-w` to the following compiler settings
- `build.extra_flags.esp32`
- `build.extra_flags.esp32s2`
7. Add `-zmuldefs` to the following compiler settings
- `compiler.c.elf.libs.esp32`
- `compiler.c.elf.libs.esp32s2`

<img width="417" alt="Captura de pantalla 2023-11-26 a la(s) 22 03 31" src="https://github.com/EstebanFuentealba/MALVEKE-Flipper-Zero/assets/442927/93084331-0a04-449f-9356-db1c0c8a90eb">
