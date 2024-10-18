## Supported sensors, platforms & related FPAs, GMSL

| Framos Sensor module  | Jetson AGX Orin developer kit | Jetson Orin Nano / NX developer kit | GMSL supported |
|-----------------------|-------------------------------|-------------------------------------|----------------|
| IMX296                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX304                |   FPA-4.A/AGX, FPA-4.A/TXA    |                 -                   |       +        |
| IMX335                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX412                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX464                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX530                |   FPA-4.A/AGX, FPA-4.A/TXA    |                 -                   |       +        |
| IMX565                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX568                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX577                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX585                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX636                |   FPA-4.A/AGX, FPA-4.A/TXA    |                 -                   |       -        |
| IMX662                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX675                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX676                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX678                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX715                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |
| IMX900                |   FPA-4.A/AGX, FPA-4.A/TXA    |              FPA-A/P22              |       +        |

## Driver features

|Supported Features           |IMX296|IMX304|IMX335|IMX412|IMX464|IMX530|IMX565|IMX568|IMX577|IMX585|IMX636|IMX662|IMX675|IMX676|IMX678|IMX715|IMX900|
|-----------------------------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|
|Gain(Analog/Digital)         |+     |+     |+     |+     |+     |+     |+     |+     |+     |+     |-     |+     |+     |+     |+     |+     |+     |
|Frame Rate                   |+     |+     |+     |+     |+     |+     |+     |+     |+     |+     |-     |+     |+     |+     |+     |+     |+     |
|Exposure                     |+     |+     |+     |+     |+     |+     |+     |+     |+     |+     |-     |+     |+     |+     |+     |+     |+     |
|Black Level                  |+     |+     |+     |+     |+     |+     |+     |+     |+     |+     |-     |+     |+     |+     |+     |+     |+     |
|Test Pattern                 |+     |+     |+     |+     |+     |+     |+     |+     |+     |+     |-     |+     |+     |+     |+     |+     |+     |
|Data Rate                    |-     |-     |+     |-     |+     |-     |+     |+     |-     |+     |-     |+     |+     |+     |+     |+     |+     |
|Master/Master Synchronization|-     |-     |+     |-     |+     |-     |-     |-     |-     |+     |-     |+     |+     |+     |+     |+     |-     |
|Master/Slave Synchronization |+     |+     |+     |+     |+     |+     |+     |+     |+     |+     |-     |+     |+     |+     |+     |+     |+     |
|Fast Trigger Mode            |+     |-     |-     |-     |-     |-     |+     |+     |-     |-     |-     |-     |-     |-     |-     |-     |+     |
|HDR                          |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |-     |

## Implemented resolutions, frame rate and number of MIPI CSI lanes

IMX296

| MODE   | RESOLUTION | MOD-DESCRIPTION | FPS -  1lane/10b |
|--------|------------|-----------------|------------------|
| 0      | 1456x1088  | FULL_PIX        | 60.37899169      |
| 1      | 1280x720   | CROP            | 90.36641594      |
| 2      | 728x544    | BINNING H2V2    | 121.534593       |




## Known limitations and issues


## Notes
