Prerequisites:
- Nvidia Jetson platform (Target System) flashed with [Nvidia JetPack/L4T currently supported by Framos drivers](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure)
    - [**Only for Thor + CTI Gauntlet**] Nvidia JetPack/L4T patched with [CTI Gauntlet BSP](https://connecttech.com/ftp/Drivers/CTI-L4T-THOR-39.2.1-V001.tgz) and flashed according to instructions from BSP package
- Nvidia Jetson platform (Target System) connected to Internet
- Install packages required for building:
    ```
    sudo apt install flex bison libssl-dev
    ```

1. Clone the Framos git repository to the Home directory on the Jetson platform:
    ```
    cd ~

    git clone https://github.com/framosimaging/framos-jetson-drivers.git
    ```
2. Checkout to the "Framos branch" depending on which version of the Nvidia JetPack(L4T) you flashed the platform with
    - **Example:** For Jetpack/L4T version 7.2.1/39.2.1 checkout to Framos branch l4t-r39.2.1

       ```
       cd ~/framos-jetson-drivers

       git checkout l4t-r39.2.1
       ```
     - "Framos branch" for desired Jetpack/L4T version can be found in [Short procedure table](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure)

3. Compile kernel modules(nvidia-oot) and device tree overlays
    ```
    cd ~/framos-jetson-drivers/build

    source target_build.sh
    build_all
    ```
4. Install kernel modules(nvidia-oot) and device tree overlays
    ```
    install_all
    ```
    NOTE: After installation, nvidia-oot kernel modules are installed in */lib/modules/.../updates/...* and device tree overlays in */boot/framos/dtbo/...*

5. Copy scripts for configuration of Image Sensors to /usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/jetson-config-camera*.py /usr/bin/.
    ```
6. Copy scripts for CrossLink configuration to /usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/crosslink_configurator /usr/bin/.
    ```
7. Copy firmware for CrossLink to /opt/framos/ :
    ```
    sudo mkdir /opt/framos
    sudo cp -r ~/framos-jetson-drivers/firmware /opt/framos/.
    ```
8. [**Only for Thor + CTI Gauntlet**] Remove files: "framos_common.ko", "max96792.ko" & "max96793.ko" if they exists. These files come with the CTI BSP and are outdated.
    ```
    cd /lib/modules/6.8.12-1021-tegra/updates/drivers/media/i2c
    sudo rm framos_common.ko
    sudo rm max96792.ko
    sudo rm max96793.ko
    ```
9. [**Only for Thor + CTI Gauntlet**] Fixing the nvgpu stack
    ```
    echo nvgpu-l4t | sudo tee /etc/nvidia-gpu-driver-override
    sudo systemctl restart nv-load-gpu-libs.service
    sudo ldconfig
    restart
    ```