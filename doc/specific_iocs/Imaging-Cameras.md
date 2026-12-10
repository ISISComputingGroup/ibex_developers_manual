# Imaging Cameras

## IOCs

```{toctree}
:glob:
:titlesonly:
:maxdepth: 1

cameras/*
```

## Imaging Cameras

These are often controlled via their own PCs running bespoke software.  Running an IOC on the camera's control PC allows the instrument control machine to communicate with it.

In general the IMAT instrument scripts run on NDXIMAT (i.e. not the remote IOC) create folders on the relevant remote PC for the data to be stored in (using the mapped drives on the NDX) and then communicates with the IOCs on the remote PC to give it the directory name and tell it to take data. So NDXIMAT may create folders on e.g. `m:\` and then pass `c:\data` to the remote computer via setting a process variable from the script. In this case if `m:` is used in the relevant camera script then `m:\data` on NDXIMAT must map to `c:\data` on the camera PC so folders are created, if not then the NDX script will fail with a remote directory missing error when it reads the directory exists PV. Drive mappings may vary depending on the camera and script used, and the new IMAT camera PC currently has both `c:\data` and `d:\data` so check all mappings are consistent.    

* M: `c$` on `IMAT-ME-CAM2` is using that camera/machine
* E: `IMAT-UCB`

### Pixelman

This has been run on the `IMAT-UCB` machine.

[Pixelman](cameras/Pixelman)

### Andor

The Andor camera is run on the `IMAT-MESSINA-DETECT` machine. It uses an areaDetector IOC to communicate.

## Troubleshooting

If the script is run and it report `Folder does not exist` then this could be because the mapping to the drives (see above) is incorrect.

On the Andor camera computer, there are two scripts on the desktop, start_epics and start_css which should be run in sequence (note the first will not finish but should sit waiting after a few seconds).  If the start_epics fails with an `ERROR: VxD not loaded` it may be a problem with camera power or USB connection.  Note the Andor camera PSU has two lights, both of which should be on.
