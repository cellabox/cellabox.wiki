## Module ID
* ID = 4

## Sensors
* Particulate Matter (PM2.5, PM10) = [Honeywell HPMA115S0-XXX](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/Honeywell_PM2.5_PM10_ParticleSensor_HPMA115SO-XXX_Datasheet.pdf)
* Temperature & humidity = [Sensirion SHTC1](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/Sensirion_Humidity_Sensors_SHTC1_Datasheet_V4.pdf)
* Barometric pressure = [ST LPS22HB](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/ST_BarometricPressure_Sensor_LPS22HB_Datasheet.pdf)

## Hardware
* Power = solar energy harvesting ([BQ25570](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/TI_BQ25570_BatteryChargerAndBuckConverter_2015.pdf)), [accumulator 1 x 18650 Li-Ion](https://github.com/cellabox/cellabox/blob/master/hw/datasheets/Panasonic_LiIon_NCR18650B.pdf)
* Vsupply = 5V (PM2.5) and 1.8V (T&H, pressure)
* Schematic = [click here](https://github.com/cellabox/cellabox/blob/master/hw/kicad/id%3D4_outdoor_pm/cellabox_outdoor_pm_schematic_id%3D4_rev%3Da.pdf)

## Firmware
* [Resource keyword for cloud](https://github.com/cellabox/cellabox/wiki/FW:-cloud-resource-key-word)
* [ADC settings (battery voltage)](https://github.com/cellabox/cellabox/wiki/FW:-ADC-settings)