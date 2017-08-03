## Enumerated Types
Several enumerated Types / constants are declared in the library and can be used as parameters to BME280 functions rather than having to type in the associated number. The types are as follow:

### Modes
The  [mode()](https://github.com/SV-Zanshin/BME280/wiki/mode()) function allows the operating mode of the BME280 to be set. There are 3 keywords that can be used as parameters: "_SleepMode_", "_ForcedMode_" and "_NormalMode_"
### Sensors
The functions [setOversampling()](https://github.com/SV-Zanshin/BME280/wiki/setOversampling()) and [getOversampling()](https://github.com/SV-Zanshin/BME280/wiki/getOversampling()) allow turning off each of the BME280 sensor individually as well as setting/retrieving the oversampling rates. There are 3 keywords that can be used as parameters: "_TemperatureSensor_", "_HumiditySensor_" and "_PressureSensor_" to indicate which sensor to use.
### Oversampling
The functions [setOversampling()](https://github.com/SV-Zanshin/BME280/wiki/setOversampling()) and [getOversampling()](https://github.com/SV-Zanshin/BME280/wiki/getOversampling()) allow oversampling rates to be set for each of the 3 sensing components of the BME280, the keywords that can be used as parameters here are: "_SensorOff_", "_Oversample1_", "_Oversample2_", "_Oversample4_", "_Oversample8_" and "_Oversample16_" to indicate which level of oversampling to use.
### IIR Filters
The [iirFilter()](https://github.com/SV-Zanshin/BME280/wiki/iirFilter()) function allows setting the [IIR filter](https://en.wikipedia.org/wiki/Infinite_impulse_response) value. The keywords that can be used as parameters here are: "_IIROff_", "_IIR2_", "_IIR4_", "_IIR8_" and "_IIR16_".
### Inactive Times#
The [inactiveTime()](https://github.com/SV-Zanshin/BME280/wiki/inactiveTime()) function allows setting the pause time between measurements while in normal mode to a number of possible values: "_inactiveHalf_", "_inactive63ms_", "_inactive125ms_", "_inactive250ms_", "_inactive500ms_", "_inactive1000ms_", "_inactive10ms_", "_inactive20ms_".
### Measure Times
The [measurementTime()](https://github.com/SV-Zanshin/BME280/wiki/measurementTime()) function returns the computed time it takes to perform one measurement cycle. There are two values that can be used as the parameter, either "_TypicalMeasure_" or "_MaximumMeasure_" to return either the typical time or the maximum possible measurement time.