Attach LED to Port 1

Attach Steering Servo to Port 2

Attach Drive PWM to Port 3

Connect to Device via name of Pilot 37 using NRF Connect (Android or iOS app)

Connect to Unknown Service with big guid

(Optional Debugger)
Connect 

### Verify LED
Select 3rd Characteristic which has 373A in the Guid

Write 00 to turn off

Write 01 to turn on

### Verify PWM
Position car so wheels are off the ground, stably supported, no cables or devices will fall into spinning wheels

#### Verify Port 1, AKA Steering
Select 4th Characteristic which has 373B in the Guid

Write D007D005 to turn the steering servo

Write D005D005 to return the steering servo to neutral

#### Verify Port 2, AKA Drive
Select 4th Characteristic which has 373B in the Guid

Write D005D007 to turn on the motor drive

Write D005D005 to turn off the motor drive

#### Verify Failsafe on disconnect
Select 4th Characteristic which has 373B in the Guid

Write D007D005 to turn the steering servo

Disconnect from the device

Observe the steering returns to neutral