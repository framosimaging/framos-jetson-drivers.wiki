Prerequisites:
- Nvidia Jetson platform (Target System) flashed with clean Nvidia JetPack 6.0 (L4T 36.3) or JetPack 6.1 (L4T 36.4)
- Nvidia Jetson platform (Target System) connected to Internet

1. Download ` framos-drivers_*_arm64.deb ` Debian file from [release page](https://github.com/framosimaging/framos-jetson-drivers/releases) to target system(Jetson platform).

2. Install Debian file:
    ```
    sudo apt install ./framos-drivers_*_arm64.deb
    ```