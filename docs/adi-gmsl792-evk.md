# FRAMOS GMSL3 camera through an ADI AD-GMSL792MIPI-EVK (L4T 39.2.1)

Chain: FRAMOS FSM:GO IMX900 → FRAMOS FFA-GMSL serializer (MAX96793) → coax → ADI
AD-GMSL792MIPI-EVK (MAX96792A) → 22-pin FFC → Jetson CSI. Verified on 2026-11-17 on an Orin NX
16 GB: 2048x1536 RAW10 at 117 fps over 2 lanes (2376 Mbit/s per lane), 7020 frames without a
CSI error.

## Overlays

Use these two instead of `fr_fpa_a_p22` and `fr_cam1-gmsl`, together with the sensor overlay
(for example `fr_imx900-cam1-2lane`):

| Overlay | What differs from the FRAMOS-board overlay |
|---|---|
| `tegra234-p3767-camera-p3768-fr_adi_gmsl792_evk-overlay.dtbo` | CAM1's reset line is held **high**. On the EVK it is the ENABLE of the deserializer's 1.2 V and 1.8 V regulators. |
| `tegra234-p3767-camera-p3768-fr_cam1-gmsl-adi-overlay.dtbo` | Deserializer at I2C **0x2a** (EVK strap 0x54); `framos,gmsl2-6gbps-startup`; `framos,keep-powered`. |

`framos,keep-powered` (fr_max96792): the driver does not toggle the reset line when the sensor
powers up or down, so the deserializer keeps the configuration made at probe. Without it, every
stream start power-cycles the EVK's deserializer, which then comes up with its strap defaults
(1.5 Gbit/s lanes, no deskew, pipe Y on stream ID 2) and no frame reaches the Jetson.

Boards with a FRAMOS deserializer do not set either property; nothing changes for them.

## EVK hardware (schematic RevA, 02_089056)

- **P1 = MIPI port A, P2 = port B.** The driver configures port A only: connect the cable to **P1**.
- The 22-pin connectors carry the Raspberry-Pi camera pinout (the schematic numbers the pins from
  the other end): D0, D1 and the clock of the port at the RPi positions, I2C, 3.3 V, and the
  enable on RPi pin 17. A Raspberry-Pi 15→22 cable (2 lanes) works from a 15-pin Jetson connector;
  check pin 1 → GND and pin 15 → 3.3 V before powering, a mirrored cable shorts 3.3 V to GND.
- An I2C switch (U1) connects the I2C of the connector whose enable pin is high.
- Straps: CFG0 = I2C 0x54, CFG1 = GMSL3 PAM4 12 Gbps. The EVK supplies 12 V power over coax and
  needs its own 5 V USB-C supply (≥ 2 A).

## Xavier NX dev-kit carrier (P3509) with the P3768 device tree

An Orin NX on the Xavier NX carrier boots the Orin Nano carrier's (P3768) device tree. The P3509
wires the two camera connectors the other way round:

| Physical connector | Behaves like P3768 | I2C mux channel | Reset/enable GPIO | CSI port |
|---|---|---|---|---|
| CAM0 | CAM1 | 1 | PAC.00 | C |
| CAM1 | CAM0 | 0 | PH.06 | A (lane polarity 6) |

So the EVK on the **physical CAM0** connector uses the CAM1 overlays above.
