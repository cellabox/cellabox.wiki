## Module ID
* ID = 3

## Sensors
* Particulate Matter (PM2.5, PM10) = [Honeywell HPMA115S0-XXX](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/Honeywell_PM2.5_PM10_ParticleSensor_HPMA115SO-XXX_Datasheet.pdf)
* Volatile Organic Compounds (VOC) and equivalent carbon dioxide (eCO2) = [Sensirion SGP30](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/Sensirion_Gas_Sensors_SGP30_Preliminary_Datasheet.pdf)
* Temperature & humidity = [Sensirion SHTC1](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/Sensirion_Humidity_Sensors_SHTC1_Datasheet_V4.pdf)
* Barometric pressure = [ST LPS22HB](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/ST_BarometricPressure_Sensor_LPS22HB_Datasheet.pdf)

## Hardware
* Power = 5Vdc (power adapter)
* Vsupply = 5V (PM2.5) and 1.8V (VOC/eCO2, T&H, pressure)
* Schematic = [click here](https://github.com/cellabox/cellabox/blob/master/hw/kicad/id%3D3_indoor_pm/cellabox_indoor_pm_schematic_id%3D3_rev%3Da.pdf)

## Firmware
* [Resource keyword for cloud](https://github.com/cellabox/cellabox/wiki/FW:-cloud-resource-key-word)
* [ADC settings (battery voltage)](https://github.com/cellabox/cellabox/wiki/FW:-ADC-settings)