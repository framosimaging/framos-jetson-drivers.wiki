## Getting Started

This user guide contains instructions on how to apply the ISP parameter override file for the FRAMOS Sensor Module Ecosystem on Nvidia Jetson platforms.

It assumes a fully setup L4T environment including appropriately setup device drivers according to the installation instructions coming with the device.


## Pre-requisites

- Installed L4T on the target Jetson device
- ISP override package in the ~/framos-jetson-drivers/isp/. folder
- FSM connected and ready to stream to the target Jetson device

**Note**: All command instructions in this user guide are performed on the target Jetson device.

**Note**: [Only for JetPack 7.2.1 (L4T 39.2.1)] To use .isp files instead of .nito files on L4T 39.2.1, you need to install the Nvidia hotfix on the platform. The hotfix is ​​located at: [Jetpack Customer IQ Migration Tools ](https://developer.nvidia.com/downloads/embedded/l4t/r39_release_v2.1/jetson_customer_iq_migration_tools_r39.2.1_jp_7.2.1_ga.zip). Unpack it and install it according to the instructions found inside. After the successful installation of the hotfix, configure the following:

    ```
    sudo mkdir -p /etc/systemd/system/nvargus-daemon.service.d
    sudo tee /etc/systemd/system/nvargus-daemon.service.d/override.conf <<'EOF'
    [Service]
    Environment=NVCAMERA_NITO_PATH=CONFIG
    Environment=NVCAMERA_NITO_DUMP_PATH=0
    EOF
    sudo systemctl daemon-reload
    sudo systemctl restart nvargus-daemon
    ```

## 1. Apply ISP override patch

There are two possibilities to apply the camera override patch:
    
- ISP override file is applied for all image sensors 
- ISP override file is applied for specific image sensor


### ISP override file is applied for all image sensors 

- copy the ISP override file to a predefined destination on the target machine

    *Example. Using IMX678_IRC650.isp file for all image sensors*

    ```
    sudo cp ~/framos-jetson-drivers/isp/IMX678_IRC650.isp /var/nvidia/nvcam/settings/camera_overrides.isp
    ```
- configure ownership of the ISP override file
    ```
    sudo chown root:root /var/nvidia/nvcam/settings/camera_overrides.isp
    ```
- configure permissions of the ISP override file
    ```
    sudo chmod 664 /var/nvidia/nvcam/settings/camera_overrides.isp
    ```
    
After this, the ISP override file will be applied to all image sensors.
    
### ISP override file is applied for a specific image sensor

To apply the ISP override file for a specific image sensor, the ISP override file must be renamed to match the image sensor badge property defined in the device tree.

- Check driver v4l2 device name

    *Example. For FSM:GO IMX678*
     
    ```
    dmesg | grep "Detected imx678 sensor"
    ```
    
    The output message appears as shown below:
    
    ```
    imx678 9-001a: Detected imx678 sensor
    ```
    
    **Driver v4l2 device name:** imx678 9-001a

- Find tegra camera platform module that matches the v4l2 driver name
    ```
    cd /sys/bus/platform/devices/tegra-camera-platform/of_node/modules/
    ls 
    ```
    The output message appears as shown below:
    ```
    nvidia@nvidia-desktop:/sys/bus/platform/devices/tegra-camera-platform/of_node/modules$ ls
    module0  module1  module2  module3  module4  module5  name
    ```
    
    Iterate through all the modules until output matches v4l2 driver name
    ```
    cat module0/drivernode0/devname
    ```
    The output message appears as shown below:
    ```
    imx678 9-001a
    ```
    **Module0 matches the v4l2 driver name**
    

    **Note**: Some target platforms could have different numbers of module nodes

- Get the badge property from the camera platform module that was found in the step above
    ```
    cat module0/badge
    ```
    The output message appears as shown below:
    ```
    imx678_bottomleft_framos
    ```
    
    **Note**: Image sensor badge properties **could differ from platform to platform**
    
    **Note**: Image sensor badge property have next naming convention *SensorName_Position_framos*. Where *Position* is also the module property. 



- copy the ISP override file to a predefined destination on the target machine and rename the ISP override file to match the badge property
    ```
    sudo cp ~/framos-jetson-drivers/isp/IMX678_IRC650.isp /var/nvidia/nvcam/settings/imx678_bottomleft_framos.isp
    ```
- configure ownership of the ISP override file
    ```
    sudo chown root:root /var/nvidia/nvcam/settings/imx678_bottomleft_framos.isp
    ```
- configure permissions of the ISP override file
    ```
    sudo chmod 664 /var/nvidia/nvcam/settings/imx678_bottomleft_framos.isp
    ```

After this, the ISP override file will be applied to a specific image sensor.
