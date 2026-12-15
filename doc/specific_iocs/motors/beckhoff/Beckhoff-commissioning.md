# Beckhoff commissioning

## Commissioning steps

These steps are for commissioning a Beckhoff on a beamline. 

### Networking

Beckhoffs are connected to NDX machines via private networks, in much the same way as the Galils. By convention Beckhoffs live in the `192.168.1.22X` range, starting at 1 for the first controller (`192.168.1.221`) 

### ADS routes

To actually communicate via the ADS transport layer you will need to set up a route on the instrument PC. To do so: 
1. (**these are included in the Windows 10 clone so should already be installed on instrument machines**) Install the XAR tools 
 A copy of these will be hosted on `<public share>\third_party_installers\special_drivers\beckhoff\`. All of the defaults are fine so this should be a case of just clicking through the wizard and installing the drivers that show up. 
2. Set up an ADS route on the NDX: 
  - `Right-click TwinCAT icon in system tray -> Router -> Edit Routes -> Add...` with these settings:
    - Advanced settings ticked, click the IP Address radio button, then enter the IP address (mentioned above) on box at top. Press the return key after entering this in the box - this seems to work better than pressing the refresh button.  
    - Static Target routes and remote routes (default) 
    - Everything else can be left as defaults
3. To confirm that this has been set up remote into the controller itself on the aforementioned IP address and check that the route to the NDX has been added automatically. You should not need to manually add a route in the controller. 

### IOC setup

The IOC (`TC_01`) should in principle be able to talk via ADS at this point but will need setting up in the respective configs. 

Macros:
- `IP_AD` - the IP address of the Beckhoff (usually `192.168.1.221`)
- `AMS_ID` - the `AmsnetID` of the Beckhoff
- `ADS_PORT` - the port to use for communication with the Beckhoff
- `MTRCTRL` - this is the controller number as shown on the table of motors.
- `PLC_VERSION` should be specified as a macro, this may be removed in future releases, more information on this is available below however it should be set to `1` for instruments running the latest code. 

Additionally, these should all be `1` if the project has been commissioned by IDD, but are optional for backwards compatibility as loading variables which do not exist causes `adsDriver` to crash:
- `FORWARD_DESC` - whether to forward the axis description from the controller. This forwards the value from `stDescription.sAxisName` to the motor record's `.DESC` field. Should be disabled if not filled in.
- `FORWARD_VELO` - whether to forward velocities from the controller. This forwards `stControl.fVelocity` to `.VELO` and `.VMAX`, and forwards `stControl.fJogVelocity` to `.JVEL`.
- `FORWARD_UNITS` - whether to forward units from the controller. This relies on `stDescription.sUnits` to be filled out for every axis.
- `ALLOW_FROZEN_OFFSETS` - whether to allow setting frozen offsets on the device. This relies on `stControl.fSetPosition` existing and should be turned off if it doesn't. 
- `ENABLE_AUTO_ON_OFF` - Whether to allow monitoring and enabling/disabling the auto-energise functionality on the Beckhoff. This relies on `stControl.bAutoEnableDisable` to be present.
- `ENABLE_HOMING_PVS` - Whether to load values from `stHomingConfig` for reading and setting things like homing position values, homing sequence numbers. 

{#beckhoff_manual_commission_step}
#### Fields that aren't automatically populated

Although commissioning a Beckhoff is far simpler than a Galil from an IBEX perspective, there are some fields that need to be set manually for each axis.  These are: 

- Engineering units (`.EGU`) (if not using the `FORWARD_UNITS` macro)
- Axis description (`.DESC`) (if not using the `FORWARD_DESC` macro)
- Soft limits - [ticket to automatically populate](https://github.com/ISISComputingGroup/IBEX/issues/8763)
- Velocities (`.VELO`, `.JVEL`, `.VMAX` and others) if not using the `FORWARD_VELO` macro.
- The `.DLY` field - which should be `0.25`

These can be set via a `caput` and will be autosaved thereafter.

#### Axes, motion setpoints, jaws

These are loaded in the usual way, you'll need to put your `axes.cmd` and `motionSetpoints.cmd` files in `motorExtensions\master\settings\<inst>\twincat\`

#### Jaws

This is currently done in the same way as any other motion controller where IBEX works out gaps and centres. This logic may move to the controller eventually, in which case we will need to use [The Jaws alias `.db`](https://github.com/ISISComputingGroup/EPICS-jaws/blob/master/jawsApp/Db/jaws_alias.substitutions) 

#### If a controller has more than 8 axes

If a controller with more than 8 axes is going to be used, the `TC` IOC will alias records to the next controller number so they are shown in the GUI. For this to work you need to make sure that the next available controller number is not (and never will be, so long as the `TC` IOC uses it) used. 

{#beckhoff_arbitrary_fields}
#### Arbitrary fields 

It was decided during [A meeting with the motion team](https://github.com/ISISComputingGroup/IBEX/issues/6916) that extra fields, for example LARMOR's air signals + bump strips will be exposed via a separate `PROG` file within the PLC. We should load these in from a `motorExtensions` `.cmd` file. Examples for LARMOR and SANS2D can be found in the settings directory of `motorExtensions\master\settings`
