## Supported sensors, platforms & related FPAs, GMSL

Supported FPAs on Jetson AGX Orin developer kit: **FPA-4.A/AGX** and **FPA-4.A/TXA**

Supported FPA on Jetson Orin Nano / NX developer kit: **FPA-A/P22**

| Framos Sensor module  | Jetson AGX Orin developer kit | Jetson Orin Nano / NX developer kit | GMSL supported |
|-----------------------|-------------------------------|-------------------------------------|----------------|
| IMX06A                |               +               |                 +  **               |        +       |
| IMX283                |               +               |                 +                   |        +       |
| IMX296                |               +               |                 +                   |        +       |
| IMX304                |               +               |                 -                   |        +       |
| IMX335                |               +               |                 +                   |        +       |
| IMX412                |               +               |                 +                   |        +       |
| IMX464                |               +               |                 +                   |        +       |
| IMX530                |               +               |                 -                   |        +       |
| IMX565                |               +               |                 +                   |        +       |
| IMX568                |               +               |                 +                   |        +       |
| IMX577                |               +               |                 +                   |        +       |
| IMX585                |               +               |                 +                   |        +       |
| IMX636                |               +               |                 -                   |        -       |
| IMX662                |               +               |                 +                   |        +       |
| IMX675                |               +               |                 +                   |        +       |
| IMX676                |               +               |                 +                   |        +       |
| IMX678                |               +               |                 +                   |        +       |
| IMX838                |               +               |                 +                   |        +       |
| IMX715                |               +               |                 +                   |        +       |
| IMX900                |               +               |                 +                   |        +       |
| VB1943/VB5943         |               +               |                 +                   |        +       |

+** limited support

## Driver features

| Framos Sensor module  | Gain(Analog/Digital) | Frame Rate | Exposure | Black Level | Test Pattern | Data Rate | Master/Master Synchronization | Master/Slave Synchronization | *Fast Trigger Mode | *Sequential Trigger Mode | HDR | Conversion gain |
|-----------------------|----------------------|------------|----------|-------------|--------------|-----------|-------------------------------|------------------------------|--------------------|--------------------------|-----|-----------------|
| IMX06A       |           +          |      +     |     +    |      +      |       +      |     /     |               /               |               /              |          /         |             /            |  /  |        /        |
| IMX283                |           +          |      +     |     +    |      +      |       +      |     /     |               /               |               /              |          /         |             /            |  /  |        /        |
| IMX296                |           +          |      +     |     +    |      +      |       +      |     /     |               /               |               +              |          +         |             +            |  /  |        /        |
| IMX304                |           +          |      +     |     +    |      +      |       +      |     -     |               /               |               +              |          -         |             -            |  /  |        /        |
| IMX335                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            |  -  |        /        |
| IMX412                |           +          |      +     |     +    |      +      |       +      |     /     |               /               |               +              |          /         |             /            |  -  |        /        |
| IMX464                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            |  -  |        +        |
| IMX530                |           +          |      +     |     +    |      +      |       +      |     -     |               /               |               +              |          -         |             -            |  /  |        /        |
| IMX565                |           +          |      +     |     +    |      +      |       +      |     +     |               /               |               +              |          +         |             +            |  /  |        /        |
| IMX568                |           +          |      +     |     +    |      +      |       +      |     +     |               /               |               +              |          +         |             +            |  /  |        /        |
| IMX577                |           +          |      +     |     +    |      +      |       +      |     /     |               /               |               +              |          /         |             /            |  -  |        /        |
| IMX585                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            |  -  |        +        |
| IMX636                |           /          |      /     |     /    |      /      |       /      |     /     |               /               |               /              |          /         |             /            |  /  |        /        |
| IMX662                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            | +** |        +        |
| IMX675                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            |  -  |        +        |
| IMX676                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            | +** |        +        |
| IMX678                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            | +** |        +        |
| IMX715                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            |  -  |        /        |
| IMX838                |           +          |      +     |     +    |      +      |       +      |     +     |               +               |               +              |          /         |             /            |  -  |        +        |
| IMX900                |           +          |      +     |     +    |      +      |       +      |     +     |               /               |               +              |          +         |             +            |  -  |        +        |
| VB1943/VB5943         |           +          |      +     |     +    |      +      |       +      |     -     |               /               |               +              |          /         |             /            |  -  |        /        |


**+** supported on sensor and implemented in driver

+** limited support

**-** supported on sensor but not implemented in driver

**/** not supported on sensor

*Fast Trigger Mode & *Sequential Trigger Mode - require an external XTRIG signal from, for example, a function generator, etc


## Implemented resolutions, frame rate, number of MIPI CSI lanes and bpp

**IMX06A**
| MODE | RESOLUTION | MOD-DESCRIPTION        | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | ---------------------- | ---------------- |----------------- |
| 0    | 8192x6144  | FULL PIX               | 15.76            | 13.86            |
| 1    | 4096x3072  | 4-2 ADJ BINNING        | 53.35            | 53.35            |
| 2    | 8192x3072  | CROP                   | 30.46            | 26.77            |
| 3    | 3840x2160  | 4-2 ADJ BINNING + CROP | 74.58            | 74.58            |
| 4    | 1920x1080  | 4-2 ADJ BINNING + CROP | 77.42            | 77.42            |


**IMX283**

| MODE | RESOLUTION | MOD-DESCRIPTION        | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | ---------------------- | ---------------- |----------------- |
| 0    | 5496x3694  | FULL_PIX               | 24.71            | 24.71            |
| 1    | 5496x3112  | CROP                   | 29.66            | -                |
| 2    | 3840x2160  | CROP                   | 42.67            | -                |
| 3    | 1920x1080  | BINNING H2V2 + CROP    | -                | 59.95            |

**IMX296**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  1lane/10b |
| ---- | ---------- | --------------- | ---------------- |
| 0    | 1456x1088  | FULL_PIX        | 60.38            |
| 1    | 1280x720   | CROP            | 90.37            |
| 2    | 728x544    | BINNING H2V2    | 121.53           |


**IMX304**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- |
| 0    | 4112x3008  | FULL-PIX        | 23.45            |
| 1    | 4096x2160  | CROP            | 30.35            |
| 2    | 3840x2160  | CROP            | 30.35            |


**IMX335**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 2616x1964  | FULL_PIX        | 30.00            | -                | 60.01            | 30.00            |
| 1    | 1920x1080  | CROP            | 59.84            | -                | 119.70           | 59.84            |
| 2    | 1320x984   | BINNING H2V2    | -                | 60.01            | -                | 60.01            |


**IMX412**

| MODE | RESOLUTION | MOD-DESCRIPTION     | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | ------------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 4056x3040  | FULL_PIX            | 29.96            | 21.72            | 59.93            | 43.45            |
| 1    | 3840x2160  | CROP                | 41.88            | 30.36            | 83.76            | 60.73            |
| 2    | 1280x720   | SCALE H3V3 + CROP   | 29.96            | 21.72            | 59.93            | 43.45            |
| 3    | 1920x1080  | BINNING H2V2 + CROP | 124.09           | -                | 248.21           | -                |


**IMX464**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 2712x1538  | FULL_PIX        | 30.00            | 30.00            | 90.00            | 60.00            |
| 1    | 1920x1080  | CROP            | 41.53            | 41.53            | 124.58           | 83.05            |


**IMX530**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- |
| 0    | 5328x4608  | FULL-PIX        | -                | 14.68            |
| 1    | 4512x4512  | CROP            | 17.93            | 14.99            |
| 2    | 5328x3040  | CROP            | -                | 21.95            |
| 3    | 4064x3008  | CROP            | 26.53            | 22.18            |
| 4    | 2656x2304  | BINNING         | -                | 53.26            |


**IMX565**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS - 2lane/8b | FPS - 2lane/10b | FPS - 2lane/12b | FPS - 4lane/8b | FPS - 4lane/10b | FPS - 4lane/12b |
| ---- | ---------- | --------------- | -------------- | --------------- | --------------- | -------------- | --------------- | --------------- |
| 0    | 4128x3008  | FULL-PIX        | 22.26          | 17.95           | 15.05           | 42.63          | 34.65           | 29.26           |
| 1    | 3840x2160  | CROP            | 30.58          | 24.68           | 20.69           | 58.43          | 47.53           | 40.16           |
| 2    | 1920x1080  | BINNING + CROP  | 113.60         | 92.43           | 78.26           | 205.59         | 170.90          | 146.17          |


**IMX568**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS - 2lane/8b | FPS - 2lane/10b | FPS - 2lane/12b | FPS - 4lane/8b | FPS - 4lane/10b | FPS - 4lane/12b |
| ---- | ---------- | --------------- | -------------- | --------------- | --------------- | -------------- | --------------- | --------------- |
| 0    | 2472x2064  | FULL-PIX        | 51.78          | 42.05           | 35.36           | 96.28          | 79.19           | 67.30           |
| 1    | 1920x1080  | CROP            | 94.16          | 76.65           | 64.55           | 173.18         | 142.96          | 121.85          |
| 2    | 1280x720   | CROP            | 94.16          | 76.65           | 64.55           | 173.18         | 142.96          | 121.85          |
| 3    | 1236x1032  | BINNING         | 183.93         | 152.18          | 129.49          | 316.81         | 268.46          | 233.03          |


**IMX577**

| MODE | RESOLUTION | MOD-DESCRIPTION     | FPS -  2lane/8/10b | FPS -  2lane/12b | FPS -  4lane/8/10b | FPS -  4lane/12b |
| ---- | ---------- | ------------------- | ------------------ | ---------------- | ------------------ | ---------------- |
| 0    | 4056x3040  | FULL_PIX            | 29.96              | 21.72            | 59.93              | 43.45            |
| 1    | 3840X2160  | CROP                | 41.88              | 30.36            | 83.76              | 60.73            |
| 2    | 1280x720   | SCALE H3V3 + CROP   | 29.96              | 21.72            | 59.93              | 43.45            |
| 3    | 1920x1080  | BINNING H2V2 + CROP | 124.09             | -                | 248.21             | -                |


**IMX585**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 3856x2180  | FULL_PIX        | 30.00            | 30.00            | 90.16            | 60.00            |
| 1    | 1920x1080  | CROP            | 58.70            | 58.70            | 176.41           | 117.39           |
| 2    | 1928x1090  | BINNING H2V2    | -                | 30.00            | -                | 60.00            |


**IMX636**

| MODE | RESOLUTION | MOD-DESCRIPTION               |
| ---- | ---------- | ----------------------------- |
| 0    | 1024x64    | Buffer size from Crosslink-NX |


**IMX662**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 1920x1080  | CROP            | 97.83            | 65.22            | 97.83            | 65.22            |
| 1    | 1280x720   | 720P MODE       | 142.40           | 94.94            | 142.40           | 94.94            |
| 2    | 640x480    | CROP            | 204.55           | 136.37           | 204.55           | 136.37           |
| 3    | 968x550    | BINNING H2V2    | -                | 96.15            | -                | 96.15            |


**IMX675**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 2608x1964  | FULL_PIX        | 66.37            | 60.64            | 80.76            | 60.64            |
| 1    | 1920x1080  | CROP            | 117.39           | 107.25           | 142.84           | 107.25           |
| 2    | 1304x982   | BINNING         | -                | 80.76            | -                | 80.76            |


**IMX676**

| MODE | RESOLUTION | MOD-DESCRIPTION     | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | ------------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 3552x3556  | FULL_PIX            | 32.59            | -                | 64.77            | 32.59            |
| 1    | 3552x2160  | CROP                | 52.97            | -                | 105.27           | 52.97            |
| 2    | 1776x1778  | BINNING H2V2        | -                | 32.59            | -                | 65.18            |
| 3    | 1768x1080  | BINNING H2V2 + CROP | -                | 52.97            | -                | 105.94           |


**IMX678**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 3856x2180  | FULL_PIX        | 30.00            | 30.00            | 72.05            | 60.00            |
| 1    | 2608x1964  | CROP            | 33.19            | 33.19            | 79.70            | 66.37            |
| 2    | 1920x1080  | CROP            | 58.70            | 58.70            | 140.97           | 117.39           |
| 3    | 1928x1090  | BINNING H2V2    | -                | 30.00            | -                | 60.00            |

**IMX838**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 3856x2180  | FULL_PIX        | 30.00            | 30.00            | 72.05            | 60.00            |
| 1    | 2608x1964  | CROP            | 33.19            | 33.19            | 79.70            | 66.37            |
| 2    | 1920x1080  | CROP            | 58.70            | 58.70            | 140.97           | 117.39           |
| 3    | 1928x1090  | BINNING H2V2    | -                | 30.00            | -                | 60.00            |


**IMX715**

| MODE | RESOLUTION | MOD-DESCRIPTION     | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | ------------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 3864x2192  | FULL_PIX            | 44.24            | 37.20            | 90.17            | 60.00            |
| 1    | 1296x720   | CROP                | 127.93           | 107.59           | 260.76           | 173.53           |
| 2    | 1920x1080  | BINNING H2V2 + CROP | -                | 70.21            | -                | 90.16            |


**IMX900**

| MODE | RESOLUTION | MOD-DESCRIPTION              | FPS - 1lane/8b | FPS - 1lane/10b | FPS - 1lane/12b | FPS - 2lane/8b | FPS - 2lane/10b | FPS - 2lane/12b | FPS - 4lane/8b | FPS - 4lane/10b | FPS - 4lane/12b |
| ---- | ---------- | ---------------------------- | -------------- | --------------- | --------------- | -------------- | --------------- | --------------- | -------------- | --------------- | --------------- |
| 0    | 2064x1552  | FULL-PIX                     | 79.02          | 64.75           | 54.82           | 125.17         | 117.03          | 72.07           | 125.17         | 117.03          | 72.07           |
| 1    | 1920x1080  | CROP                         | 109.50         | 90.07           | 76.46           | 171.22         | 160.49          | 100.02          | 171.22         | 160.49          | 100.02          |
| 2    | 1032x776   | SUBSAMPLING 1/2 (COLOR)      | 222.57         | 215.86          | 136.61          | 222.57         | 215.86          | 136.61          | 222.57         | 215.86          | 136.61          |
| 2    | 1032x776   | SUBSAMPLING 1/2 (MONOCHROME) | 255.96         | 217.11          | 187.86          | 396.52         | 351.33          | 249.43          | 396.52         | 376.35          | 249.43          |
| 3    | 2064x154   | SUBSAMPLING 1/10             | 485.60         | 419.74          | 368.71          | 655.74         | 631.53          | 452.50          | 655.74         | 631.53          | 452.50          |
| 4    | 1024x720   | 2x2 AVERAGING + CROP (MONOCHROME)               | 255.96         | 217.11          | 187.86          | 396.52         | 351.33          | 249.43          | 396.52         | 376.35          | 249.43          |


**VB1943/VB5943**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS - 2lane/10b GS | FPS - 2lane/10b RS | FPS - 2lane/12b RS | FPS - 4lane/10b GS | FPS - 4lane/10b RS | FPS - 4lane/12b RS |
| ---- | ---------- | --------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ |
| 0    | 2560x1984  | FULL_PIX        | 50.00              | 25.00              | 22.48              | 100.01             | 50.00              | 50.00              |
| 1    | 2064x1552  | CROP            | 50.00              | 25.00              | 22.48              | 100.01             | 50.00              | 50.00              |
| 2    | 1920x1080  | CROP            | 50.00              | 25.00              | 22.48              | 100.01             | 50.00              | 50.00              |

GS - Global Shutter, RS - Rolling Shutter (selected with the "Global/Rolling Shutter Mode" control)

- 12-bit modes support Rolling Shutter only (Global Shutter is switched to Rolling Shutter automatically)
- NIR output ("RGB-NIR/RGB/NIR Mode" control) is available only in Global Shutter 10-bit mode, otherwise it falls back to RGB-NIR



## Known limitations and issues
- Sensors that have support for changing the Data Rate control only work at the maximum data rate for specific resolution
- Hard-coded pixel clock in dtree. Changing the data rate will result in stream not working
- In Argus(ISP) on the exposed(highly bright) parts of the image, traces of a purple tint may be visible
- Binning mode is not supported for color sensors in Argus(ISP)
- Argus(ISP) does not support resolutions of height and/or width less than 256 pixels
- Argus(ISP) does not support 8-bit per-pixel modes
- Argus(ISP) does not support mixed Bayer pixel format modes

## Notes
