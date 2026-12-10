# ADA Pilot hardware

ADA Pilot is a CAN sensor node built around the Adafruit Feather STM32F405 Express. The carrier board connects a u-blox SAM-M8Q GNSS receiver, an ICM-42670-P inertial sensor, a DPS310 barometer, and a BMM150 magnetometer. Two JST GH connectors carry the same CAN bus so the node can sit between other devices.

> **Legacy design — revise before building.** Some original parts are now obsolete, including the DPS310 barometer and BMM150 magnetometer. Before ordering boards, update the bill of materials and check each replacement against the footprint, pinout, supply voltage, and firmware driver. The BMM350, for example, is not a drop-in replacement for the BMM150.

## Project files

Open [`ada_pilot_hw.kicad_pro`](ada_pilot_hw.kicad_pro) in KiCad 10. The [schematic](ada_pilot_hw.kicad_sch), [PCB layout](ada_pilot_hw.kicad_pcb), and project-specific symbol and footprint libraries are included. The [bill of materials](docs/bom.csv) is exported from the schematic and includes distributor part numbers where specified. Firmware is not part of this repository.

## Hardware status

**Development revision — not ready for fabrication.** The schematic passes ERC in KiCad 10.0.8, but the PCB does not yet match it. In particular, the schematic specifies a 330 mF ELNA DSK-621 backup capacitor at C4; the layout still uses the previous footprint. The board outline and the ground connections at U7 also need correction before generating production files.

For bench testing, use one 5 V source at a time. The Feather USB VBUS pin is connected directly to the board's 5 V rail: do not connect a powered USB host while external 5 V is applied. The two voltage-sense inputs expect signals already scaled to the ADC range; their series resistors do not divide a 5 V input down to 3.3 V.

## License

The design files are released under the [MIT License](LICENSE).
