# Operational Recommendations 
These operational recommendations are behaviors or activities that don't have to be strictly followed but should be used if you don't want undefined behavior to happen. While it is unlikely that an operator is able to do anything that "bricks" a satellite permanently (the flight software has safeguards to stop that!) not following these recommendations may cause operator confusion or put the satellite in a bad state that can only be reset by one of the onboard safeguards. 

## Ops Recommendation #1: Calculating CRC
If you are trying to do CRC stuff, use the calculator in tools/bin rather than a random one on the internet. Starch has a good reason for this, which is that F Prime implements a particular CRC algorithm and an online tool might not use the same one.

## Ops Recommendation #2: Changing LoRa Parameters in Flight
Flight recommendation:
- Disable LoRa Transmit before changing any parameters about the radio
- This allows the events confirming the changes to queue with enough of a window for them to later be downlinked after the ground station parameters are synced. 
- Note that LoRa parameters only take affect once transmitting is enabled

# Operational Constraints
Operational constraints describe behavior that might be unexpected when taking certain actions on the flight software.

## Ops Constraint #1: Software Stall When Preparing an Update
### Short summary

When running `PREPARE_IMAGE` FSW stalls for 5 seconds

### Steps to reproduce

1. Run `PREPARE_IMAGE`
2. Observe WatchDog LED and Events stop
3. `PREPARE_IMAGE` finishes, LEDs and events are resored

Possible causes:
1. Bad real-time priorities
2. Flash erase prevents software running as software is run from flash
3. Priority inversion of some form.

Work around:
1. Procedural: only run updates when not doing delicate activities

### Expected behavior

Software should continue.

### Actual behavior

Software stops

Ops Constraint #2: Packet Collisions During Uploads
Short summary

During uploads, the current ground station can transmit packets too quickly, causing packets to overlap and corrupt each other.

Description

The ground station does not block on radio transmit completion, allowing multiple packets to be sent before the radio is ready. This can cause packet interleaving and operator confusion, especially during uploads.

Workaround

Until the radio library is updated to block on transmit completion, operators must run the ground station with the correct radio cooldown and in spew mode:

LoRa Mode 8: radio_cooldown = 2

LoRa Mode 7: radio_cooldown = 1

Ground station radio parameters must match flight radio parameters.

