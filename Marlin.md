## Firmware Backup

```
bin\avrdude -p m2560 -c wiring -P com12 -b 115200 -F -Cetc\avrdude.conf -U flash:r:marlin.hex:i
bin\avrdude -p m2560 -c wiring -P com21 -b 115200 -F -Cetc\avrdude.conf -U eeprom:r:marlin_conf.eep:i
```