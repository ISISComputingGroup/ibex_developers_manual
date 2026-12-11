# Office Testing

## setup galil in office

there is a galil 2000 series in rack in office

* add moxa in r3 office rack to your computer
* in `globals.txt` define `GALILCONFIGDIR` to point back at your old settings area e.g. to `c:/instrument/settings/config/ndwABCD/configurations/galil` - by default it look in motor extensions, but it is more convenient to have this defined outside your epics area so you can update that without losing settings 
* create a `galil01.cmd` in this area looking like https://github.com/ISISComputingGroup/EPICS-motorExtensions/blob/1d224aabdd8016020dd78bb26512ad899c1681f9/settings/oscillatingCollimator/galil01.cmd

You need to define `GALILADDR` and `MTRCTRL` macros - either add to a config or edit globals.txt with something like 
```
GALIL_01__GALILADDR="COM143 38400"
GALIL_01__MTRCTRL=1
```
the COM port will be different for you, but keep the 38400 number. This is the baud rate for the galil RS232 serial connection
which for the office galil is 38400 (you may see 115200 on instruments)

## Soft Reset Galil

Rather than pushing the button on the controller you can run
```
caput %MYPVPREFIX%MOT:DMC01:SEND_STR_CMD "RS"
```
This is useful if you are testing commands that make use of variables on the galil and you want to clear these
e.g. when testing power loss detection logic that uses existance of some galil local variables to determine this
