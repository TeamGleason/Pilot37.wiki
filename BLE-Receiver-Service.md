# Service

Note: GUIDs for this service and the characteristic need to be altered as these have semantics defined by published standards.

The service currently has the GUID 0x1816 (Cadence Sensor)

### Characteristics

#### Vehicle Identification (GUID 0x2A5C)
This readable characteristic supplies a non-null terminated ascii string indicating the identification of the controlled vehicle.  The assumption is that the software talking to this receiver will look that up and identify the gpios/servos present on that device, etc.  A more self-describing interface is possible.

#### Heartbeat (GUID 0x2A37)
This write-without-response characteristic consists of a single byte written to indicate 'host presence'.  If this characteristic is not written to in 400ms, the receiver will go into failsafe mode and set all GPIOs and PWMs outputs to the failsafe value indicated in config.c.  All subsequent PWM/GPIO commands will be silently ignored until the resumption of the heartbeat writes.

#### GPIO control (GUID 0x1810)
This write-without-response characteristic consists of a single byte per configured GPIO output with 0 representing on and any other value representing logic on.  All GPIOs are set though this is not done atomically as that requires careful consideration of GPIO groupings.  GPIO settings are persistent until the device goes into failsafe when the values are set to their failsafe configuration.

#### PWM control (GUID 0x1808)

This write-without-response characteristic consists of a half word per configured PWM output.  In the current configuration, a range of 0 to 20,000 to describe a PWM maximum period of 20ms.  To drive a servo with a 1.5ms pulse, the value of 1500 would be written for that output.   PWM settings are persistent until the device goes into failsafe when the values are set to their failsafe configuration.  Additionally, to reduce the interrupt rate for potential sequence change, PWM changes are only considered every 100 ms.
