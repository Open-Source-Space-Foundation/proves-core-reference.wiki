## Ops Recommendation #1: Calculating CRC
If you are trying to do CRC stuff, use the calculator in tools/bin rather than a random one on the internet. Starch has a good reason for this, which is that F Prime implements a particular CRC algorithm and an online tool might not use the same one.

## Ops Recommendation #2: Changing LoRa Parameters in Flight
Flight recommendation:
- Disable LoRa Transmit before changing any parameters about the radio
- This allows the events confirming the changes to queue with enough of a window for them to later be downlinked after the ground station parameters are synced. 
- Note that LoRa parameters only take affect once transmitting is enabled