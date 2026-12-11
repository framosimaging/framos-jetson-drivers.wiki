The interactive version of the `jetson-config-camera` tool on the Jetson platforms can be started with the following command:

```
sudo jetson-config-camera.py
```
The window, as shown below, will open in the terminal. Menus can be navigated using arrow keys and ENTER. Instructions for applying device tree overlays are displayed in the window.

For Jetson AGX Orin or Jetson Thor + CTI Gauntlet carrier b.:
```
  =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |             Select attached FPA to your Jetson device:             |
 |                                                                    |
 |                            FPA-4.A/AGX                             |
 |                            FPA-4.A/TXA                             |
 |                                Exit                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
  ====================================================================
```

For Jetson Orin Nano & Jetson Orin NX:
```
  =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |             Select attached FPA to your Jetson device:             |
 |                                                                    |
 |                             FPA-A/P22                              |
 |                                Exit                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
  ====================================================================
```

Available options in the example windows above represent FRAMOS Processor Adaptor, and they are platform specific. Available options in the example windows below represent camera (sensor) connectors, and they are platform specific. On Jetson AGX Orin & Thor + CTI Gauntlet carrier b. there are four connectors on the FPA named `J5-J8`. 
Jetson Orin Nano & Jetson Orin NX have two camera connectors:  `CAM0` and `CAM1`. After selecting the correct FPA and a connector, for example the `J5` on the Jetson AGX Orin, a sensor, number of lanes and GMSL configuration must be selected in following steps.

```
 =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |             Configure camera connector on FPA-4.A/AGX:             |
 |                                                                    |
 |                            Configure J5                            |
 |                            Configure J6                            |
 |                            Configure J7                            |
 |                            Configure J8                            |
 |                                None                                |
 |                                                                    |
 |                                Back                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
   ====================================================================
```

```
   =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |          Configure an image sensor on J5 on FPA-4.A/AGX:           |
 |                                                                    |
 |                               IMX565                               |
 |                               IMX577                               |
 |                               IMX662                               |
 |                               IMX676                               |
 |                               IMX678                               |
 |                               IMX900                               |
 |                                None                                |
 |                                                                    |
 |                                Back                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
  ====================================================================
```

```
  =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |     Configure number of lanes for IMX565 on J5 on FPA-4.A/AGX:     |
 |                                                                    |
 |                              2 lanes                               |
 |                              4 lanes                               |
 |                                None                                |
 |                                                                    |
 |                                Back                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
  ====================================================================
```


```  
  =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |     Configure GMSL for 2 lanes on IMX565 on J5 on FPA-4.A/AGX:     |
 |                                                                    |
 |                              No GMSL                               |
 |                                GMSL                                |
 |                                                                    |
 |                                Back                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
  ====================================================================
```

System reboot is required after applying a device tree overlay. Selecting option `Save and reboot to reconfigure` will reboot the system automatically. 

```
  =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |             Configure camera connector on FPA-4.A/AGX              |
 |                                                                    |
 |        Re-configure J5-IMX565-2Lanes-No GMSL on FPA-4.A/AGX        |
 |                            Configure J6                            |
 |                            Configure J7                            |
 |                            Configure J8                            |
 |                   Save and reboot to reconfigure                   |
 |                  Save and exit without rebooting                   |
 |                        Discard all changes                         |
 |                                Exit                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
  ====================================================================
```

Multiple image sensor packages can be installed simultaneously to use different image sensors. If multiple sensors are used at the same time, a device tree overlay must be applied for each sensor. That includes the case where the sensors of the same type will be used on multiple ports. The `jetson-config-camera` tool will list device tree overlays for all installed image sensor packages. Navigating between pages of all available overlays is possible by using `LEFT` and `RIGHT` arrow keys.

The exmple below shows case where two of camera connectors are configured.

```
  =================== Jetson Config Camera v2.0.0 ====================
 |                                                                    |
 |                                                                    |
 |             Configure camera connector on FPA-4.A/AGX              |
 |                                                                    |
 |        Re-configure J5-IMX565-2Lanes-No GMSL on FPA-4.A/AGX        |
 |                            Configure J6                            |
 |         Re-configure J7-IMX662-4Lanes-GMSL on FPA-4.A/AGX          |
 |                            Configure J8                            |
 |                   Save and reboot to reconfigure                   |
 |                  Save and exit without rebooting                   |
 |                        Discard all changes                         |
 |                                Exit                                |
 |                                                                    |
 |                                                                    |
 |                                                                    |
  ====================================================================
```

It is sufficient to reboot the system once that all connectors are configured.

After reboot, check with `dmesg` command if the driver is loaded properly.
For example, for the Sony IMX662 on J6 connector:

  ```
    dmesg | grep "Detected imx662 sensor"
  ```
  The output message should be similar to the message shown below:
  ```
    [    7.788918] imx662 13-001a: Detected imx662 sensor
  ```
