## Serial Connection

* Baud rate: `250000`

## Firmware Backup

```
bin\avrdude -p m2560 -c wiring -P com12 -b 115200 -F -Cetc\avrdude.conf -U flash:r:marlin_code.hex:i
bin\avrdude -p m2560 -c wiring -P com21 -b 115200 -F -Cetc\avrdude.conf -U eeprom:r:marlin_conf.eep:i
```