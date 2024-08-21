### 1.3.2 Command line version

Alternatively, device tree overlays can be applied using the command line version of the `jetson-config-camera` tool. In this version, overlay files are passed as arguments. A general usage example is shown below.

```
sudo jetson-config-camera-cli.py <option> [arguments]
```

To get the list of all available overlays, pass the `list`, `-l` option:

```
sudo jetson-config-camera-cli.py -l
```

In the example below, command line version of the tool is used to configure Jetson Orin Nano with IMX662 sensor on the connector CAM0 streaming on 1 lane. The overlay for a FPA device must be specified each time the tool is launched. The exact name of a FPA can be verified with the `-l` option.

```
sudo jetson-config-camera-cli.py -n "Framos FPA-A/P22" "Framos IMX662-CAM0-2Lane".
```

Multiple sensors can also be configured with the command line version of the tool. In the first example below, Jetson Orin Nano was configured with two IMX662 sensors. The second example shows usage for two different sensors.

```
 sudo jetson-config-camera-cli.py -n "Framos FPA-A/P22" "Framos IMX662-CAM0-2Lane" "Framos IMX662-CAM1-2Lane"
```

```
 sudo jetson-config-camera-cli.py -n "Framos FPA-A/P22" "Framos IMX662-CAM0-2Lane" "Framos IMX678-CAM1-2Lane"
```

For a configuration with the GMSL, the GMSL attribute is appended to the name of a configuration.
```
 sudo jetson-config-camera-cli.py -n "Framos FPA-A/P22" "Framos IMX662-CAM0-2Lane-GMSL" "Framos IMX678-CAM1-2Lane-GMSL"
```

Reboot is required after applying the device tree overlays.

After reboot, check with `dmesg` command if the driver is loaded properly.
For example, for the Sony IMX662 on J6 connector:

  ```
    dmesg | grep "Detected imx662 sensor"
  ```
  The output message should be similar to the message shown below:
  ```
    [    7.788918] imx662 13-001a: Detected imx662 sensor
  ```