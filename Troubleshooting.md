For general troubleshooting, uploading the firmware, check **[Web Installer](https://github.com/EstebanFuentealba/MALVEKE-Flipper-Zero/blob/main/webinstaller/README.md)**


# The faps do not run. 
`I'd get a parse error, but now I get nothing. I can tell it to read the cartridge and it will just say "Loading" forever.`

there might be a few factors that could be affecting things.

Which firmware and version are you using? Before sending, I tested the boards with **last** version of the [Oficial Firmware](https://flipperzero.one/update).

- When you connect the board to the Flipper, do you see this image?

  <img src="https://github.com/user-attachments/assets/fe32fee0-4eef-4a4d-9918-9fc839904b68" width="640" />

- Check that your Expansion Modules settings are correct. To do this, go to `Settings` > `Expansion Modules`, and ensure `Listen UART` is set to **USART**.

  <img src="https://github.com/user-attachments/assets/b5ccee95-a5ac-4377-8b09-4504c328f950" width="640" />

- If the above steps are complete, perform a `reboot`, and after the reboot, press the **RST** button on the board.

  <img src="https://github.com/user-attachments/assets/ec501d7c-26a8-4b37-b6cf-2533cec2fcfb" width="640" />

  **Video Demo**

  [<img src="https://i.ytimg.com/vi/WprraGtVYVA/maxresdefault.jpg" width="640" />](https://www.youtube.com/watch?v=WprraGtVYVA)

- Also, try cleaning the cartridges—the old trick of a quick blow can be enough.

   <img src="https://github.com/user-attachments/assets/72928358-5100-48ef-b6f9-a3d662ba2d7b" width="640" />


- Lastly, remember that game cartridges should always face forward, and the GB Camera should be positioned with the serial number facing forward.

   | GB/GBC/GBA Cartridge | GB Camera/GB Pocket Camera | 
   |---|---|
   | <img src="https://github.com/user-attachments/assets/8eb2e597-e061-46a2-b637-a6d2deff4f3e" width="320" /> | <img src="https://github.com/user-attachments/assets/fe729a4b-e767-4e83-a245-d5f428ed5c33" width="320" /> |


If the above steps didn’t resolve your issue, you can **create a new issue** on GitHub and provide detailed information about your problem:

[Create a new issue](https://github.com/EstebanFuentealba/MALVEKE-Flipper-Zero/issues/new)



