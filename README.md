# Pico Stretch

This is an RP2350B Dev board that breaks out all 48 GPIO pins.

It follows the original footprint of the RP2040 dev board, but adds 12 pins on each side.

Pinout:

```
1	GPIO0	        64	VBUS
2	GPIO1	        63	VSYS
3	GND	            62	GND
4	GPIO2	        61	3v3_EN
5	GPIO3	        60	3v3
6	GPIO4	        59	ADC_VREF
7	GPIO5	        58	GPIO28
8	GND	            57	GND
9	GPIO6	        56	GPIO27
10	GPIO7	        55	GPIO26
11	GPIO8	        54	RUN
12	GPIO9	        53	GPIO22
13	GND 	        52	GND
14	GPIO10	        51	GPIO21
15	GPIO11	        50	GPIO20
16	GPIO12	        49	GPIO19
17	GPIO13	        48	GPIO18
18	GND	            47	GND
19	GPIO14	        46	GPIO17
20	GPIO15	        45	GPIO16
21	GPIO23	        44	GPIO47/ADC7
22	GPIO24          43	GPIO46/ADC6
23	GPIO25	        42	GPIO45/ADC5
24	GPIO29	        41	GPIO44/ADC4
25	GPIO30	        40	GPIO43/ADC3
26	GPIO31	        39	GPIO42/ADC2
27	GPIO32	        38	GPIO41/ADC1
28	GPIO33	        37	GPIO40/ADC0
29	GPIO34	        36	GPIO39
30	GPIO35	        35	GPIO38
31  GND             34  GND
32  GPIO36          33  GPIO37
```

## PSRAM (U6)

U6 is an 8 MB QSPI PSRAM: AP Memory APS6404L-3SQR-SN, LCSC [C5333729](https://www.lcsc.com/product-detail/C5333729.html)
(3.3 V, SOP-8 150 mil). Espressif ESP-PSRAM64H and ISSI IS66WVS16M8FBLL-104NLI (16 MB) use the same pinout and
also work. Do not fit ESP-PSRAM32: it is a 1.8 V part (earlier versions of the BOM named it by mistake).

U6 is optional and marked DNP, so it is not in bom.csv or positions.csv. Solder it yourself, or clear DNP on U6
and regenerate the production files to have JLC fit it. Close JP1 to connect its chip select to GPIO0 (GPIO0
is then no longer free for UART0 TX).

## Newer board

[Pico Stretch 2](https://github.com/jvanderberg/pico-stretch2) is a re-layout of this board (shorter QSPI and
USB routing, PSRAM chip select on GPIO0 or GPIO47). This repository stays as the tested v1 design.

## Production files for JLCPCB

The production files for JLCPCB are in the 'production' directory.

There are two sets, made from the same board. Both have the same parts and the same rotations:

- JLCImport set (used for the verified JLC order preview): pico-stretch-gerbers.zip (Gerbers and drill files,
  also unpacked in gerbers/), pico-stretch-bom.csv and pico-stretch-cpl.csv. pico-stretch-report.txt is
  JLCImport's check of each part against JLC's own footprint.
- Fabrication Toolkit set: pico-stretch.zip (Gerbers), bom.csv and positions.csv (BOM and placements).

When ordering:

- Choose epoxy-filled and capped vias: the board has vias in pads.
- Select the castellated holes option.
- Check part rotations in JLC's placement preview, especially U1, U3, U4 and U6.
- L1 (AOTA-B201610S3R3-101-T, C42411119) is often out of stock at JLC: pre-order it into your JLC parts
  library or consign it. Do not substitute another inductor; the RP2350 regulator needs this
  polarity-marked part.

## Changes since the first production files

- U6 is APS6404L-3SQR (C5333729) and marked DNP; the BOM previously named ESP-PSRAM32 (1.8 V) with no part number.
- C3-C6 now carry their LCSC number (C1525) in the BOM.
- C24 is 4.7 µF (C19666), matching the other regulator capacitors; it was 4.7 nF.
- positions.csv rotations for U1, U3 and U4 now match the board (the Fabrication Toolkit's automatic
  rotation table was adding +90/+180/+270 to these EasyEDA footprints).
- Silk ADC labels corrected (GPIO47 = ADC7 ... GPIO41 = ADC1); README pins 60/61 corrected.
