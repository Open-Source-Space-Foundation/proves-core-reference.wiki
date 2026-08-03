DRAFT @nateinaction intends to work more on this starting Monday, July 27, 2026

Please feel free to start and flesh this out if you feel inclined!

TODO: Update current list with links to previous examples. Probably use david-cubesat repo `configure` branch as example. Maybe a video showing how to determine spacecraft orientation? Maybe make each bullet a separate section. Explain how to load sequences with screenshots and so on and so on.

* Set hmac key in TcSecurityDeframer: PR #472
* Format filesystem
* load sequences
* determine spacecraft orientation and set in `ImuManager.fpp` 
* wire detumble Manager in topology
* wire mode manager in topology
* Set spacecraft ID in `ComCfg.fpp`
* Set Sat NameArg in Amateur Radio fpp
* Check bypass commands (F-Prime Dictionary ReferenceDeploymentTopologyDictionary.json, make sure the Op-Code numbers are the same as the kBypassOpCodes in Bypasser.cpp)
* Set radio downlink delay to a prime number that is not the same as any satellites deploying in the same pod
* Delete Antenna folder to set the satellite to armed
* Change the HardCodedStartup.h for to 1 
* Uplink code into second bootloader slot (USP - preload but do not use)
* (Cal Poly Pomona only) Set RTC time to Proc time
* Delete pre-deployment telemetry

* Delete pre-deployment telemetry

Write Down the Following Values:
* Boot Count
* Sequence Number
* List all files
* Idle Power Consumption

Cal Poly only:
* Set Spacecraft ID to 4
* Set NameArg to `Taygeta`
* Set RTC Time parameter default to Proc time

TXST only:
* Set Spacecraft ID to 5
* Set NameArg to `Maia`
* Merge Mosaic component into branch

Once the USP code is in the filesystem:
* Update.updater.UPDATE_IMAGE_FROM
* Use scripts in the tools/bin/calculate-crc.py to get CRC calculator to calculate CRC of zephyr.signed.bin
* Update.updater.PREPARE_UPDATE (software will freeze for a little)
* Update.updater.CONFIGURE_NEXT_BOOT, TEST