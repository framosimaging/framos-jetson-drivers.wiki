Prerequisites:
- Installed Ubuntu 22.04 OS on Host System.
- Installed [Nvidia JetPack/L4T currently supported by Framos drivers](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure) - It can be downloaded from [SDK Manager](https://developer.nvidia.com/embedded/downloads#?search=SDK) with its [SDK Manager Download Instructions](https://docs.nvidia.com/sdk-manager/download-run-sdkm/index.html). Log in required.
- Downloaded Nvidia JetPack/L4T Kernel Source - refer to "Kernel Customization" chapter in Nvidia Jetson Development Guide. It is recommended to follow the instructions in the "Obtaining the Kernel Sources" section.

   - Checkout to correct "source_sync tag" for desired Nvidia JetPack/L4T.
    ```
    cd <install-path>/Linux_for_Tegra/source
    ./source_sync.sh -k -t <source_sync tag>
    ```
    - **Example:** For Jetpack/L4T version 6.2/36.4.3 checkout to "source_sync tag" jetson_36.4.3
         ```
         ./source_sync.sh -k -t jetson_36.4.3
         ```

- Downloaded & Extracted Toolchain - refer to the "Jetson Linux Toolchain" chapter in the Nvidia Jetson Development Guide. [Bootlin Toolchain GCC 11.3 Direct Download link](https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v3.0/toolchain/aarch64--glibc--stable-2022.08-1.tar.bz2)

- Run a script from Nvidia that installs the packages required for flashing:
    ```
    sudo <install-path>/Linux_for_Tegra/tools/l4t_flash_prerequisites.sh
    ```
- Install packages required for building:
    ```
    sudo apt install flex bison libssl-dev
    ```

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
3. Checkout to the "framos-jetson-drivers branch" depending on which version of the Nvidia JetPack(L4T) you flashed the platform with
    - **Example:** For Jetpack/L4T version 6.2/36.4.3 checkout to framos-jetson-drivers branch l4t-r36.4.3

       ```
       cd ~/framos-jetson-drivers

       git checkout l4t-r36.4.3
       ```
     - "framos-jetson-drivers branch" for desired Jetpack/L4T version can be found in [Short procedure table](https://github.com/framosimaging/framos-jetson-drivers?tab=readme-ov-file#short-procedure)

4. Copy & replace Nvidia clean L4T source files & folders with Framos modified files & folders from github
    ```
    cp -r ~/framos-jetson-drivers/source/hardware $L4T_SOURCE/.
    cp -r ~/framos-jetson-drivers/source/nvidia-oot $L4T_SOURCE/.
    ```
5. Copy script for building to $L4T_DIR path:
    ```
    cp ~/framos-jetson-drivers/build/cross-compile_build.sh $L4T_DIR
    ```
6. [Only for JetPack 6.0 (L4T 36.3)] Copy kernel fix provided by NVIDIA [here](https://forums.developer.nvidia.com/t/camera-vi-jp-6-0-r36-3-fixes-for-raw-image-corruption-line-artifacts-through-vi-mode/299834)
    ```
    cp ~/framos-jetson-drivers/source/kernel/kernel-jammy-src/drivers/of/address.c $L4T_SOURCE/kernel/kernel-jammy-src/drivers/of/
    ```
7. Cross-compile kernel image, kernel modules(nvidia-oot) and device tree overlays
    ```
    cd $L4T_DIR

    source cross-compile_build.sh
    build_all
    ```
8. Install kernel image, kernel modules(nvidia-oot) and device tree overlays to the $L4T_DIR/rootfs
    ```
    install_all
    ```
9. Copy scripts for configuration of Image Sensors to $L4T_DIR/rootfs/usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/jetson-config-camera*.py $L4T_DIR/rootfs/usr/bin/.
    ```
10. Copy scripts for CrossLink configuration to $L4T_DIR/rootfs/usr/bin/ :
    ```
    sudo cp ~/framos-jetson-drivers/tools/crosslink_configurator $L4T_DIR/rootfs/usr/bin/.
    ```
11. Copy firmware for CrossLink to $L4T_DIR/rootfs/opt/framos/ :
    ```
    sudo mkdir $L4T_DIR/rootfs/opt/framos
    sudo cp -r ~/framos-jetson-drivers/firmware $L4T_DIR/rootfs/opt/framos/.
    ```
12. Flash Jetson platform (Target System)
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