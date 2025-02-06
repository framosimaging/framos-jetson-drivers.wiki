Prerequisites:
- Nvidia Jetson platform (Target System) flashed with [Nvidia JetPack/L4T currently supported by Framos drivers](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure)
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
2. Checkout to the "framos-jetson-drivers branch" depending on which version of the Nvidia JetPack(L4T) you flashed the platform with
    - **Example:** For Jetpack/L4T version 6.2/36.4.3 checkout to framos-jetson-drivers branch l4t-r36.4.3

       ```
       cd ~/framos-jetson-drivers

       git checkout l4t-r36.4.3
       ```
     - "framos-jetson-drivers branch" for desired Jetpack/L4T version can be found in [Short procedure table](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure)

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

5. [Only for JetPack 6.0 (L4T 36.3)] Copy the kernel Image that contains the [bug-fix](https://forums.developer.nvidia.com/t/camera-vi-jp-6-0-r36-3-fixes-for-raw-image-corruption-line-artifacts-through-vi-mode/299834) from NVIDIA.
   It is recommended to backup original Image beforehand and uncomment backup options in /boot/extlinux/extlinux.conf
    ```
    sudo cp ~/framos-jetson-drivers/build/Image /boot/
    ```

6. Copy scripts for configuration of Image Sensors to /usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/jetson-config-camera*.py /usr/bin/.
    ```
7. Copy scripts for CrossLink configuration to /usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/crosslink_configurator /usr/bin/.
    ```
8. Copy firmware for CrossLink to /opt/framos/ :
    ```
    sudo mkdir /opt/framos
    sudo cp -r ~/framos-jetson-drivers/firmware /opt/framos/.
    ```