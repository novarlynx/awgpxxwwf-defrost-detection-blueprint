# awgpxxwwf-defrost-detection-blueprint
Blueprint for detecting when a GE AWGP08WWF / AWGP12WWF window heat pump has entered defrost, by detecting a predictable pattern the unit does.

Requires plugging the unit into a smart plug w/ energy monitoring capabiliy (I use a ThirdReality Zigbee Smart Switch Gen2)
Turns on an input_boolean when in a defrost, and turns it back off later.
Can also set a switch entity to turn on or off for backup heat during defrost.

How it works:
I noticed on my unit (AWGP08WWF) while looking at power use logs that it does a very predictable pattern when choosing to defrost or not. 
  1. Unit shuts down its compressor. Power drops below 100W.
  2. Unit shuts down its fan a few seconds later. Power drops down to 6W.
  3. 40 second time delay
  4. Reversing valve disengages and unit starts its compressor to begin the defrost.

So far i've tested this a few times when we had a cold snap and it worked every time.

Link to import the blueprint here:
https://raw.githubusercontent.com/novarlynx/awgpxxwwf-defrost-detection-blueprint/main/awgp_detect_defrost.yaml
