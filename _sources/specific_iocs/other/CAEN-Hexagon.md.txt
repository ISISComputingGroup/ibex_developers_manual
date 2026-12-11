# CAEN Hexagon (MUX Data Acquisition Electronics)

The CAEN hexagon is the data acquisition used on MUX. It is currently controlled by the CAENMCA IOC (`CAENMCA_01`). There are two hexagon hardware boxes, but these are controlled from a single IOC so both hardware stops and starts at the same time. They will be running their ISISICP DAE in simulation mode which is purely to log sample environment data, recently from a McLennan rotation stage. To avoid confusing users simulation mode is not printed in the dashboard. The CAEN IOC syncs run number with the simulated DAE and also writes its own data files. So you will have the usual log and nxs file as per an instrument plus some extra bin and nxs files from the hexagon. The hexagon raw `.bin` files currently have a rather strange file timestamp due to a clock issue in the hexagon hardware.

Data is published to the usual instrument network archive on `d:`, but to the `autoreduced` subfolder at the moment

The hexagon runs in event mode (which it calls list mode). It is running embedded linux and generates a file locally, this local disk is served via samba and looks like a windows network share. At the end of acquisition the CAEN IOC copies files from the hexagon onto the local computer, runs a script to convert these `.bin` to `.nxs`, then archives both sets of files. The ISISICP also saves a nexus file, but this has suffix `.nxs_se`. The `.nxs` file that is generated contains a link to open the sample environment from `.nxs_se` so both files are needed for analysis.

Scripting uses usual `begin` and `end` commands, however these have local modifications to start the hexagon which in turn starts the simulated ISISDAE/isisicp. Run numbers are synced between hexagon and simulated DAE, the custom dashboard db has been changed to read values from the hexagon not the ISISDAE ioc.

Files on the hexagon digitiser have names like `HEX0_00000213_ch0.bin` - there are 2 hexagons with 2 channels, so 4 files in all like this. The end of a run goes like:
- CAENMCA_01 IOC stops hexagon from acquiring and stops ISISDAE too
- CAENMCA_01 creates an initial `.nxs` file - this contains all information except hexagon events from the *.bin files
- The `copydata.bat` script is spawned which then
- - reopens the `.nxs` and then reads all the `*.bin` to insert events into the file
- - moves the `*.bin` and `*.nxs*` files to the archive
 
## Troubleshooting


### Hexagon loses connection with IOC

Sometimes the hexagon loses connection with the IOC, this can be due to a hexagon spontaneous reboot or it may have hung. If you see errors like `exception in pollerTask: CAENMCA::GetData(): Generic error` then
- try an IOC restart
- try a hexagon power cycle then an IOC restart

After a hexagon power cycle, a timing register needs to be set on the hexagon using the CAEN MCA2 vendor software to make the event/list mode work properly. The scientists know about this and will do this. 

If the timing register is not set properly then you will see a `WARNING: Timing registers not set` appear in the log files for the IOC.

### Data file numbers out of sync

This usually happens if one of the hexagons has had a problem and a run was ended while one of them was not working as the hexagons create data files based on a run number sent to them. If there have been communication issues, the run number can be reset by running `set_run_number.bat` in `C:\Instrument\Apps\EPICS\support\CAENMCA\master` and giving the number to set. BE CAREFUL - giving the wrong number can overwrite unsaved data on the hexagon, so it is important the correct number is given. This can be checked either by looking in the hexagon digitiser file shares (this is `\\ip.address.of.hexagon\storage` and is mapped with appropriate credentials on the instrument, see configuration macros for IP address of two hexagons, and look in the ibex subfolder of the share) or asking the scientist. After resetting the run number wait 10 seconds (for autosave) and then restart ibex. Alternatively, if you wish to avoid a full ibex restart, you can kill `isisicp` and then restart `CAENMCA_01`     

### Noisy electronics

The hexagon cannot write files larger than 2GiB without failing; this can be caused by electronic noise on a detector channel.

This may cause the (simulated) ISISICP run state to de-sync from the hexagon run state - to fix this, manually stop the acquisition in each hexagon using it's OPI.
