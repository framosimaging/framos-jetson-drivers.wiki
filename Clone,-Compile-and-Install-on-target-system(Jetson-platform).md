Prerequisites:
- Nvidia Jetson platform (Target System) flashed with Nvidia JetPack 6.0 (L4T 36.3)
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

2. Compile kernel modules(nvidia-oot) and device tree overlays
    ```
    cd ~/framos-jetson-drivers/build

    source target_build.sh
    build_all
    ```
3. Install kernel modules(nvidia-oot) and device tree overlays
    ```
    install_all
    ```
    NOTE: After installation, nvidia-oot kernel modules are installed in */lib/modules/5.15.136-tegra/updates/...* and device tree overlays in */boot/framos/dtbo/...*

4. Copy the kernel Image that contains the [bug-fix](https://forums.developer.nvidia.com/t/camera-vi-jp-6-0-r36-3-fixes-for-raw-image-corruption-line-artifacts-through-vi-mode/299834) from NVIDIA.
   It is recommended to backup original Image beforehand and uncomment backup options in /boot/extlinux/extlinux.conf
    ```
    sudo cp ~/framos-jetson-drivers/build/Image /boot/
    ```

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