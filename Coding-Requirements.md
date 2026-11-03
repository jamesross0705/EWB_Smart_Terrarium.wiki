I'm not a very strong coder, so this is an unorganized laundry list of goals:

Assign MOSFET for Pump Control, MOSFET for Mist Control, Heater Control, Soil Temp Sensor, Soil Humidity Sensor (analog), Air Temp/Humidity Sensor, and Case Fan Control 

Pump Control will be for aesthetic purposes, no conditions

Mist control will be driven by air humidity and soil humidity

Heater control will be driven by soil temperature

Case fan control will be driven by air temp/humidity 

Optimally, the sensors should be powering by digital pins on a schedule to prevent early wear and corrosion on the sensors -- 100% runtime is not required and will only lower the life of the componentry

We will also need to report the sensor data to a serial, and do any conversions required to be in useful units. Often, results are different depending on their attachment to the 3.3/Digital or 5V rail, so we need to watch this

I have no experience with LCD screens, but if we could have the air temp/humidity and soil temp/humidity reported on the screen, that would be wonderful.

Expected issues: Pumps not performing within specs, Heater not performing within specs, corrosion of componentry (silicone RTV and sequenced runtime should help), case fans not performing within specs. Programming issues could of course be a pain, but we can worry about that later -- one step at a time. 