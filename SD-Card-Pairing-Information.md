Starting with Bloopair v1.1.0 device pairings are stored on the SD Card instead of next to the official controller pairings on the Wii U.
The pairings are stored under `wiiu/bloopair/devices` on the SD Card using the device address as the filename.

All files start with the following header:

| Offset | Size | Name | Description         |
|--------|------|------|---------------------|
| 0x00   | 1    |Version | Currently always 0. |
| 0x01   | 1    |Device Type | BR/EDR = 0xB1, Switch = 0xB2, Switch 2 = 0xB3, BLE = 0xB4 |
| 0x02   | 2    |Vendor ID |  |
| 0x04   | 2    |Product ID |  |

Depending on the device type, BR/EDR and Switch pairings continue with the 16-byte link key.
Switch 2 pairings continue with the 16-byte LTK. All other BLE pairings continue with the following format:

| Offset | Size | Name | Description         |
|--------|------|------|---------------------|
| 0x06   | 1    |Address type |  |
| 0x07   | 16    |LTK |  |
| 0x17   | 8    |Rand |  |
| 0x1F   | 2    |EDIV |  |