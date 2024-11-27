# 1. Getting started

This document contains information on how to run an HDR stream on the Nvidia Jetson platform. The supported mode is digital overlapping (DOL2) combining two images. Other HDR modes (Clear, DOL3, etc.) are not supported.

![HDR example](https://github.com/framosimaging/framos-jetson-drivers/wiki/images/hdr_example.png)

## 1.1 Prerequisites

- Supported Nvidia Jetson platforms
  - Jetson AGX Orin
  - Jetson Orin Nano/NX
- Supported image sensors
  - IMX662
  - IMX676
  - IMX678
- Nvidia Jetson platform flashed with Nvidia JetPack
  - For exact version check `framos-jetson-drivers`
- Nvidia Jetson platform (Target System) connected to the Internet
- `framos-jetson-libsv` installed on the target systems. Follow the installation instructions on [this link](https://github.com/framosimaging/framos-jetson-libsv/wiki/FRAMOS-Sensor-Module-Ecosystem-%E2%80%90-Software-User-Guide).
- FSM:GO module connected to the platform via MIPI or GMSL. 

# 2. Streaming

Once everything is installed you can visualize the results with the argus_camera tool.

**NOTE**: You can visualize only with the argus_camera tool since display_image does not use the ISP needed to merge the images.

To get the DOL2-HDR stream you should copy the camera_overrides.isp file from the ISP package. After that, detect the desired mode and run:

```bash
/opt/framos/libsv/argus/argus_camera --sensormode=<DOL_MODE>
 ```

**NOTE**: The ISP package is deployed as Download with your FSM:GO shipping notification.

**NOTE**: Maximum single exposure image can be 16 bit, and after fusion can be extended to maximum 20 bit.

## 2.1 Changing HDR exposure ratio

If your requirements on the long and short exposure are different than the default ones, modify source code and change the following parameters in the device tree:

```bash
min_hdr_ratio
max_hdr_ratio
min_exp_time
max_exp_time
```

`hdr_ratio` is the ratio between the long and the short exposure which Nvidia calls DRE. This is set to 16 as the default value.

If you want to try other possibilities, Nvidia recommends setting this parameter to the powers of two. Additionally, you must also change the following parameters in the `camera_overrides.isp` file:

Example with DRE equal to 16:

```bash
wdr.DOL.v4.EnableDOL = TRUE;
ae.wdr.DreMin = 16;
ae.wdr.DreMax = 16;
 ```

**NOTE**: Values in the camera_overrides file override the values in the device tree. However, Nvidia's recommendation is to change both values.

**NOTE**:The minimum and maximum of short and long exposure are computed dynamically in the driver depending on the frame rate. You can check the output of dmesg to get this value and update them for your reference in the device tree. These values should satisfy the following conditions:

```bash
min_exp_time = 16 * min_short_exposure; 
max_exp_time =  16 * max_short_exposure;
```

## 2.2 Changing exposure limits

**NOTE**: Changing exposure limits is not recommended.

If given bounds on the exposures do not meet your requirements you can change them by changing the RHS1 register in the driver.

By increasing this value you can increase the upper bound of the short exposure and the lower bound on the long exposure.

The restrictions on the value of the RHS1 register are as follows:

| Sensors         | Mode           | Restrictions (n = 0, 1, 2, ...)                                  |
| --------------- | -------------- | -----------------------------------------------------------------|
| IMX662, IMX678  | All pixel      | 2n + 1                                                           |
| IMX662, IMX678  | Binning        | 4n + 1                                                           |
| IMX676          | All modes      | 4n + 2                                                           |

There are also restrictions related to other registers that are implemented in the code, in addition, the RHS1 register should be smaller than the SHR0 register.

After the RHS1 register is configured, the following parameters in the device tree must be adapted:

```bash
active_h
num_of_lines_offset_0
```

If `RHS_NEW = RHS_DEFAULT + x` the formula for your changes for all pixel modes are:

```bash
active_h_new = active_h_old + x
num_of_lines_offset_0_new = num_of_lines_offset_0_new + x // 2  
```

For binning mode, the following formulas apply:

```bash
active_h_new = active_h_old + x // 2
num_of_lines_offset_0_new = num_of_lines_offset_0_old + x // 4
```

The maximum long and short exposure are computed in the driver, you can set the values in the device tree for reference as described in the previous subsection.

**NOTE**: Image sensors support gain setting for both long and short exposure frame individually. To keep the ratio between images constant, in driver, these gains are set to same value.

# 3. Tuning guide

For thorough tuning of the scene, we recommend contacting your Framos representative. Below are some simple changes that resolve the common artefacts.

## 3.1 Pink artefacts or saturation of static image

![Pink artefacts static](https://github.com/framosimaging/framos-jetson-drivers/wiki/images/pink_artefact_static.png)

Possible solutions:

- In argus GUI set lower exposure compensation, you will get the darker image without pink artefacts
- If you prefer not to use auto exposure, you can remove AE.lock in argus_camera GUI and reduce gain via v4l2 commands

## 3.2 Pink artefacts with fast-moving objects

![Pink artefacts dynamic](https://github.com/framosimaging/framos-jetson-drivers/wiki/images/pink_artefact_dynamic.png)

Set AE.lock in argus camera, reduce short and long exposure (keep the ratio if possible), and increase gain via v4l2-ctl commands.

## 3.3 Loss of sharpness

![Loss of sharpness](https://github.com/framosimaging/framos-jetson-drivers/wiki/images/loss_of_sharpness.png)

DOL2 technology combines two images, which may result in a slight loss of sharpness. To mitigate this increase the 'Edge Enhance Strength' in the `argus_camera` GUI.

# 4. Contact

Framos can support you on projeect basis with the extenting and tuning for your individual needs - just contact us at support@framos.com.

&nbsp;