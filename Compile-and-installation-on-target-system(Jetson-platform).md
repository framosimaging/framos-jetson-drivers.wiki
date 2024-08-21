### 1.2.1 Compile and installation on target system(Jetson platform)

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

4. Copy scripts for configuration of Image Sensors to /usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/jetson-config-camera*.py /usr/bin/.
    ```
5. Copy scripts for CrossLink configuration to /usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/crosslink_configurator /usr/bin/.
    ```
6. Copy firmware for CrossLink to /opt/framos/ :
    ```
    sudo mkdir /opt/framos
    sudo cp -r ~/framos-jetson-drivers/firmware /opt/framos/.
    ```
7. [Configuration of Image Sensors on the Jetson platform (Target System)](https://github.com/framosimaging/framos-jetson-drivers/wiki/FRAMOS-Sensor-Module-Ecosystem-%E2%80%90-Driver-User-Guide#13-configuration-of-image-sensors-on-the-jetson-platformtarget-system)