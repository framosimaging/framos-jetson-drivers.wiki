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

## Implemented resolutions, frame rate, number of MIPI CSI lanes and bpp

IMX296
| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  1lane/10b |
| ---- | ---------- | --------------- | ---------------- |
| 0    | 1456x1088  | FULL_PIX        | 60.37899169      |
| 1    | 1280x720   | CROP            | 90.36641594      |
| 2    | 728x544    | BINNING H2V2    | 121.534593       |

IMX304
| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- |
| 0    | 4112x3008  | FULL-PIX        | 23.44729657      |
| 1    | 4096x2160  | CROP            | 30.3517771       |
| 2    | 3840x2160  | CROP            | 30.3517771       |

IMX335
| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 2616x1964  | FULL_PIX        | 30.00165009      | -                | 60.01140217      | 30.00165009      |
| 1    | 1920x1080  | CROP            | 59.84371694      | -                | 119.7035947      | 59.84371694      |
| 2    | 1320x984   | BINNING H2V2    | -                | 60.01140217      | -                | 60.01140217      |

IMX412
| MODE | RESOLUTION | MOD-DESCRIPTION     | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | ------------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 4056x3040  | FULL_PIX            | 29.96250372      | 21.72175869      | 59.92500745      | 43.44643541      |
| 1    | 3840x2160  | CROP                | 41.88248712      | 30.36332635      | 83.76497425      | 60.7307316       |
| 2    | 1280x720   | SCALE H3V3 + CROP   | 29.96250372      | 21.72175869      | 59.92500745      | 43.44643541      |
| 3    | 1920x1080  | BINNING H2V2 + CROP | 124.0893702      | -                | 248.2136067      | -                |

IMX464
| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  2lane/10b | FPS -  2lane/12b | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| 0    | 2712x1538  | FULL_PIX        | 30.00003         | 30.00003         | 90.00009         | 60.00006         |
| 1    | 1920x1080  | CROP            | 41.52688716      | 41.52688716      | 124.5806615      | 83.05377433      |

IMX530
| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- |
| 0    | 5328x4608  | FULL-PIX        | -                | 14.68349434      |
| 1    | 4512x4512  | CROP            | 17.92988697      | 14.98729078      |
| 2    | 5328x3040  | CROP            | -                | 21.95108245      |
| 3    | 4064x3008  | CROP            | 26.52891439      | 22.17507309      |
| 4    | 2656x2304  | BINNING         | -                | 53.26220344      |

IMX565
| MODE | RESOLUTION | MOD-DESCRIPTION | FPS - 2lane/8b | FPS - 2lane/10b | FPS - 2lane/12b | FPS - 4lane/8b | FPS - 4lane/10b | FPS - 4lane/12b |
| ---- | ---------- | --------------- | -------------- | --------------- | --------------- | -------------- | --------------- | --------------- |
| 0    | 4128x3008  | FULL-PIX        | 22.25549666    | 17.95027272     | 15.04648612     | 42.63068864    | 34.65171561     | 29.25982018     |
| 1    | 3840x2160  | CROP            | 30.57677584    | 24.66776224     | 20.68725545     | 58.43087394    | 47.52842675     | 40.1615458      |
| 2    | 1920x1080  | BINNING + CROP  | 113.6002181    | 92.42827566     | 78.2599985      | 205.5921053    | 170.8981037     | 146.1748953     |







## Known limitations and issues


## Notes
