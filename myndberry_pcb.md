# MYNDberry PCB
**MYNDberry** is a software and hardware project that makes MYND compatible with a Raspberry Pi Zero 2W running Moode OS. This page is about the MYNDberry PCB which connects the Raspberry Pi and MYND, the software is described #here#.

## How to install MYNDberry PCB into your MYND

The installation process for the PCB is quite simple and only requires basic tools like a PH1 phillips screwdriver, a 2.5mm (M3) allen key and a small flathead screwdriver. However since it involves a lot of steps, we created a tutorial video you can watch [here](https://youtu.be/ylnddET77GY)

## How to get your MYNDberry PCB
The PCB was designed for SMD assembly since low cost PCB assembly services like JLCPCB or PCBWay make wit easy to obtain complete boards for everyone without having to solder anything. Here is the process for ordering through JLCPCB:

Download these production files: [MYNDberry_PCB_Purchase_Requirements.zip](https://github.com/teufelaudio/mynd-hardware/releases/latest/download/MYNDberry_PCB_Purchase_Requirements.zip)

- Visit JLCPCB.com and make an account (this is necessary for the rest of the ordering process)
- Once logged in, go back to JLCPCB.com click on "Order Now" in the top right corner
  - Drag the "MYNDberry-V1_0_All_Options.zip" file onto the big "Add gerber file" area and wait until upload and calculations are complete
  - If everything worked, the dimensions fiels should show 83.82 x 45.72 mm
  - Select the number of PCBs you want to order at "PCB Qty", note that the more PCBs you order, the cheaper they get per unit.
  - Select the color you want your PCBs in, we (of course) suggest red but any other color apart from yellow is possible and costs the same, even though delivery time may be slightly longer.
  - In the sidebar on the right, under PCB Build Time, select "24 hours PCBA Only"
  - Scroll down to "PCB Assembly" section and tick the switch in the top right corner if not already ticked.
  - Leave the settings as they are, just make sure that "PCBA Type" is set to "Economic" and Assembly Side is "Top Side"
- Click "NEXT" in the right sidebar

- You can now inspect the pcb if you want, then click "NEXT" again
  - Drag the "MYNDberry-V1_0_All_Options_bom" file to "Add BOM File" and "MYNDberry-V1_0_All_Options_positions.csv" to "Add CPL File"
  - Click "Process BOM & CPL"

- You should see a list with all components and no errors anywhere
  - In this configuration, all extras that are not required for just a Raspberry Pi(see ###here###) are populated.
- If you don't need them, deselect:
  - CN1: Stemma Qt port to easily add I2C devices to RasPi
  - U2 & H3: USB-UART converter for easier debugging of MYND or other devices
  - U1: Additional low I(q) LDO for always on 3.3V
  - (some resistors will still be added but are basically free so it's easier to keep them)
- Click "NEXT"

- You can see the now populated PCB, click "NEXT"
- With all options and 5 boards, the total cost should be ~37€
  - In the "Product Description" box in the sidebar, select "Audio and Video Appliance / Audio Equippment"
  - Click "Save to Cart"

- You should now see the shopping cart with one item, select that item then click "Secure Checkout" in the sidebar
  - Add your shipping information, then click "Continue"

- Depending on your order quantity you might have "IOSS" shipping available, this is the easiest way to automatically take care of custom duties and taxes. Select one of the providers based on how quickly you want the board, the shorter the shipping time, the more expensive shipping gets.
- Click "Continue"
  - Select your preferred payment method and check if you can use some coupons that save money.
- **Pay and then feel giddy with glee since in a while, you will have your own custom made MYNDberry PCB** :)


## Additional info about the PCB

You can find the schematic in the downloaded zip or [here](https://github.com/teufelaudio/mynd-hardware/blob/main/MYNDberry/production/Schematic.pdf), the KiCad files are in the "MYNDberry" folder.

MYND was developed with extensibility in mind so all the necessary power and signal lines are available on the 2.54mm pin header that usually connects it to the Bluetooth PCB. We have desingend an "adapter" PCB that replaces the usualy Bluetooth PCB and instead routes them to a RasPi. Most of the function is in making the physical connections and holding the Raspberry Pi in place, however it also adds a switched 5V line that is used to power the RasPi. This makes it possible for the MCU to fully power down the RasPi even while charging, which would usually keep all internal 3.3V and 5V power lines enabled.

Additionally this PCB also has extra features such as a footprint for mini ESP32-S3/nRF/RP2040 etc. modules and an additional low I(q) 3.3V LDO that is always running, even when the PCB is switched off. 

It also connects the USB lines which usually would enable USB audio playback to an onboard USB-UART converter. The UART lines are not connected to anything by default but can be connected either to the MYND's internal debug UART port or any other added device you'd like to control inside MYND.

It also offers easy connection points for many of the MCU's and RasPi's peripherals like I2C/UART or other GPIOs including a Stemma Qt connector.

The Board was made in KiCad specifically to be smd soldered by a PCB service such as JLCPCB or PcbWay. The already exported files make ordering your own already populated and soldered MYNDberry PCB very easy. The assembled boards get much cheaper if you order in higher quantities so it might be worth finding other people for a combined order.



