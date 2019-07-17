## Firmware Backup

```
bin\avrdude -p m2560 -c wiring -P com12 -b 115200 -F -Cetc\avrdude.conf -U flash:r:marlin.hex:i
bin\avrdude -p m2560 -c wiring -P com21 -b 115200 -F -Cetc\avrdude.conf -U eeprom:r:marlin_conf.eep:i
```

## Likeable features

* `AUTO_FAN_PIN` (Configuration_adv.h)<br/>
  Firmware controlled hotend fan
* `NOZZLE_PARK_FEATURE` (Configuration.h)<br/>
  Move nozzle out of the way
* `ADVANCED_PAUSE_FEATURE` (Configuration_adv.h)<br/>
  Adds support for `M600` and `M125`
* `PARK_HEAD_ON_PAUSE` (Configuration_adv.h)<br/>
  Moves head out of the way when a print is paused
* `EMERGENCY_PARSER` (Configuration_adv.h)<br/>
  Enables `M108` command to interrupt long-running processing
