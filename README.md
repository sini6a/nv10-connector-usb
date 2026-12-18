# NV10 Money Acceptor USB Connector

![PCB](/Assets/PCB.jpg)
Small PCB for connecting an NV10 Money Acceptor to a computer via USB.

Requires an external 12V / 1A power supply connected to the 12V pads. Connect to the computer using a USB Type-B cable.

| Folder / file | Contents |
|---|---|
| `nv10-connector-usb.kicad_*` | KiCad project: schematic, PCB |
| [`Gerbers/`](Gerbers/) | Fabrication outputs (Gerbers, drill files) |
| [`Footprints.pretty/`](Footprints.pretty/) | Footprint library |
| [`Models/`](Models/) | 3D models |
| `Assets/` | Images |

## Assembly

Required parts:
- USB Type-B receptacle
- 2x10 2.54 mm pitch header

The board connects directly to the NV10. Reprogramming is supported and functionality has been tested.

Upload the Gerber files to a PCB manufacturer and assemble the required components.

## License

[CERN Open Hardware Licence Version 2 - Permissive](LICENCE.md)

## Contributing

Contributions are welcome. Open an issue to discuss proposed changes.

## Support

If you find this project useful, you can buy me a coffee:

<a href="https://buymeacoffee.com/sini6a"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="50"></a>
