![USB host shield](https://github.com/gdsports/esp8266-usb-host-demos/raw/master/images/usbhostshield.png)

The labels such as GPIO14/SCK/D5 refer to the pins on the WeMos D1.


                 .-----.
                 |     |
         .-------| USB |-----------------------.
         |       .-----.                       |
         | .----.                              |
         | |    |  Keyes USB Host          [ ] |
         | .-.  |                       GND[ ] |
         | |O|  .----.   .-----------------[ ] | GPIO14/SCK/D5
         | .-.       |   |   .-------------[ ] | GPIO12/MISO/D6
         | [ ]RST    |   |   |   .---------[ ] | GPIO13/MOSI/D7
         | [ ]3V3    |   |   |   |     SS  [ ] | GPIO15/SS
         | [ ]5v     |   |   |   |  .--INT [ ] | GPIO13
         | [ ]GND    |   |   |   |  |  GPX [ ] | GPIO12
         | [ ]GND    |   |   |   |  |          |
         | [ ]Vin    |   |   |   |  |      [ ] | GPIO14/D5
         |           |   |   |   |  |      [ ] | GPIO2/TX1/D4
         | [ ]       |   |   |   |  |      [ ] | GPIO0/D3
         | [ ]       |   |   |   |  |      [ ] | GPIO4/SDA/D2
         | [ ]       |   |   |   |  .------[ ] | GPIO5/SCL/D1
         | [ ]       |   |   |   |         [ ] | GPIO16/D0
         | [ ]      RST SCK MISO |         [ ] | TX>1
         | [ ]      [ ] [ ] [ ]  |         [ ] | RX<0
         |          [ ] [ ] [ ]  |             |
         |          GND MOSI 5V  |             |
         |     ICSP      |-------. ____________/
          \_______________________/


All of the following are modifications to the USB host shield. The D1 is not
modified. Once modified, the shield should not be used with 5V boards such as
the Uno and Mega.

1. Cut the INT trace between the two pads. See the red cut line in the photo.
   Be sure to verify the two pads are not connected using a multimeter.

2. Connect INT to GPIO5/SCL/D1. See the short blue wire in the photo.

3. Remove 2x3 ICSP header. Clear the holes with a solder sucker or solder wick.

4. Connect GPIO14/SCK/D5 to ICSP-SCK. See the white wire in the photo.

5. Connect GPIO12/MISO/D6 to ICSP-MISO. See the yellow wire in the
photo.

6. Connect GPIO13/MOSI/D7 to ICSP-MOSI. See the green wire in the photo.

7. Connect RST to ICSP-RST. Unfortunately, there is no hole next to the RST
   pin. So ICSP-RST is connected to a pad on the reset button.  See the long
   blue wire in the photo.

8. To avoid driving the ESP8266 with 5V, disable the voltage level converter
   (74HCT125) by lifting the power pin. See the red cut mark between the blue and
   green wires. This is pin 14 (VCC) of the 74HCT125.

Then short/bridge the INT and MISO pads to bypass the converter. See green
marks on the photo.

If this shield is used with ARM based Arduino boards (Due, Zero, M0, etc.) this
modification should be done. None of the ARM boards are 5V tolerant. Most
(all?) have native USB host hardware but driver support is poor compared to the
USB host shield.
