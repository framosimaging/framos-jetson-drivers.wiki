Prerequisites:
- Installed Ubuntu 22.04 OS on Host System.
- Installed [Nvidia JetPack/L4T currently supported by Framos drivers](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure) - It can be downloaded from [SDK Manager](https://developer.nvidia.com/embedded/downloads#?search=SDK) with its [SDK Manager Download Instructions](https://docs.nvidia.com/sdk-manager/download-run-sdkm/index.html). Log in required.
- Downloaded Nvidia JetPack/L4T Kernel Source - refer to "Kernel Customization" chapter in Nvidia Jetson Development Guide. It is recommended to follow the instructions in the "Obtaining the Kernel Sources" section.

   - Checkout to correct "Nvidia tag" for desired Nvidia JetPack/L4T.
    ```
    cd <install-path>/Linux_for_Tegra/source
    ./source_sync.sh -k -t <Nvidia tag>
    ```
    - **Example:** For Jetpack/L4T version 7.2.1/39.2.1 checkout to "Nvidia tag" jetson_39.2.1
         ```
         ./source_sync.sh -k -t jetson_39.2.1
         ```

- Run a script from Nvidia that installs the packages required for flashing:
    ```
    sudo <install-path>/Linux_for_Tegra/tools/l4t_flash_prerequisites.sh
    ```
- Install packages required for building:
    ```
    sudo apt install flex bison libssl-dev
    ```

- Downloaded & Extracted Toolchain - refer to the "Jetson Linux Toolchain" chapter in the Nvidia Jetson Development Guide. ["Crosstool-NG Toolchain gcc" Direct Download link](https://developer.nvidia.com/downloads/embedded/L4T/r38_Release_v2.0/release/x-tools.tbz2)


1. Export full path of *Linux_for_tegra*, *Linux_for_Tegra source* and *toolchain* directories:
    ```
    export L4T_DIR=<install-path>/Linux_for_Tegra
    export L4T_SOURCE=<install-path>/Linux_for_Tegra/source
    export TOOLCHAIN_DIR=<install-path>/<toolchain>
    ```
2. Clone the Framos git repository to the Home directory on the host system:
    ```
    cd ~

    git clone https://github.com/framosimaging/framos-jetson-drivers.git
    ```
3. Checkout to the "Framos branch" depending on which version of the Nvidia JetPack(L4T) you flashed the platform with
    - **Example:** For Jetpack/L4T version 7.2.1/39.2.1 checkout to Framos branch l4t-r39.2.1

       ```
       cd ~/framos-jetson-drivers

       git checkout l4t-r39.2.1
       ```
     - "Framos branch" for desired Jetpack/L4T version can be found in [Short procedure table](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure)

4. Copy & replace Nvidia clean L4T source files & folders with Framos modified files & folders from github
    ```
    cp -r ~/framos-jetson-drivers/source/hardware $L4T_SOURCE/.
    cp -r ~/framos-jetson-drivers/source/nvidia-oot $L4T_SOURCE/.
    ```
5. Copy script for building to $L4T_DIR path:
    ```
    cp ~/framos-jetson-drivers/build/cross-compile_build.sh $L4T_DIR
    ```
6. Cross-compile kernel image, kernel modules(nvidia-oot) and device tree overlays
    ```
    cd $L4T_DIR

    source cross-compile_build.sh
    build_all
    ```
7. Install kernel image, kernel modules(nvidia-oot) and device tree overlays to the $L4T_DIR/rootfs
    ```
    install_all
    ```
8. Copy scripts for configuration of Image Sensors to $L4T_DIR/rootfs/usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/jetson-config-camera*.py $L4T_DIR/rootfs/usr/bin/.
    ```
9. Copy scripts for CrossLink configuration to $L4T_DIR/rootfs/usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/crosslink_configurator $L4T_DIR/rootfs/usr/bin/.
    ```
10. Copy firmware for CrossLink to $L4T_DIR/rootfs/opt/framos/ :
    ```
    sudo mkdir $L4T_DIR/rootfs/opt/framos
    sudo cp -r ~/framos-jetson-drivers/firmware $L4T_DIR/rootfs/opt/framos/.
    ```
11. Flash Jetson platform (Target System)
   - for AGX Orin Developer Kit
        ```
        cd $L4T_DIR

        sudo ./flash.sh jetson-agx-orin-devkit internal
        ```

- for Orin Nano Developer Kit (**with microSD card**)
        ```
        cd $L4T_DIR

        sudo ./flash.sh jetson-orin-nano-devkit internal
        ```
- for Orin Nano Developer Kit or Orin NX SOM with Orin Nano carrier board(**with NVME**)
        ```
        cd $L4T_DIR

        sudo ./flash.sh jetson-orin-nano-devkit-nvme internal
        ```