# PCB Design

Describe a gadget, or the circuit you have on a breadboard, and get its circuit board: Claude works out the parts and the wiring, the board is laid out and routed, KiCad checks it, and you get the files a board maker takes.

## What you can ask

- "Design a PCB for a plant watering gadget: an ATtiny85, a soil moisture sensor, a small 5 V pump and a status LED."
- "Turn my breadboard into a circuit board I can order: Arduino Nano, a DS18B20 temperature sensor on D2, a relay module on D7 and a small I2C display."
- "Make a circuit board for an ESP32 with a BME280 sensor, USB-C and two buttons, with M3 screw holes."

## What you get

- A picture of the finished board, front and back
- The Gerber and drill files that a board maker takes, in one ZIP
- The KiCad project with board and schematic, to go on with it yourself
- The schematic as a PDF and a parts list as a CSV file
- What KiCad's checks found, how wide the traces with much current are, and the pins of the chips, to compare with their data sheets

Say what should change, such as another plug, a smaller board or one more sensor, and Claude makes the board again with that change. Parts that you don't mention stay where they are as long as there is room. The traces are routed again.

## What it can't do

KiCad checks the board against its rules and the schematic for electrical errors. The tool looks for a missing capacitor, an LED without a resistor, a supply pin left open and similar slips. Nobody checks whether the circuit does what it is meant to do: compare the pins with the data sheets, hold bought modules against the names printed on the board, and order the smallest number first.

Boards have two layers, up to 200 x 200 mm and 80 parts, all on the front. They are for low voltage only: the plugin makes no boards for mains voltage and lays out no antennas or high-speed connections. When a connection finds no way, the board comes back unfinished, and the answer says so. The parts list has no order numbers of a shop.

The boards of this plugin's tests were checked with KiCad and looked at one by one. None of them has been made and soldered yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A board takes one run, and so does each changed version. A list that can't be built takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the board's name, the list of parts and their connections to api.pagespool.com. The list is saved on the server until the board is done, and is deleted then. The pictures, the files and the text of the answer are deleted 24 hours after that. Until then Claude can get new download links for you. A link works for 60 minutes, and anyone who has it can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your circuit.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The boards are routed by [Freerouting](https://github.com/freerouting/freerouting) and checked, drawn and exported by [KiCad](https://www.kicad.org/), with the symbols, footprints and 3D models of the KiCad libraries.

## Trademarks

KiCad® is a registered trademark of LF Projects, LLC. Arduino, ESP32, ATtiny85 and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the KiCad project, Freerouting or any of them.
