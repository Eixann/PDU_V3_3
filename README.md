<p align="center">
  <img src="Images/bottom_inner.png" alt="ORCA UGM PDU V3.3 rev 2, bottom board, parts side" width="80%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-KiCad%209-314CB0?logo=kicad&logoColor=white" alt="KiCad 9" />
  <img src="https://img.shields.io/badge/-Infineon%20PROFET%20BTS70012--1ESP-E30034?logo=infineon&logoColor=white" alt="Infineon PROFET" />
  <img src="https://img.shields.io/badge/-ESP32--S3--Zero-E7352C?logo=espressif&logoColor=white" alt="ESP32-S3-Zero" />
  <img src="https://img.shields.io/badge/-CAN%20500%20kbit%2Fs-444444" alt="CAN 500 kbit/s" />
  <img src="https://img.shields.io/badge/-4S%20Li--ion%2016.8%20V-555555" alt="4S 16.8 V" />
  <img src="https://img.shields.io/badge/-8%20channels-0A7E07" alt="8 channels" />
  <img src="https://img.shields.io/badge/-2%20boards%2C%202%20layer%201%20oz-B87333" alt="2 boards, 2 layer 1 oz" />
  <img src="https://img.shields.io/badge/-JLCPCB-1E73BE" alt="JLCPCB" />
</p>

**PDU V3.3 rev 2** is the power distribution unit of the ORCA UGM underwater vehicle. It switches the 4S thruster
battery to 8 thruster ESCs through 8 Infineon PROFET+2 high-side switches (BTS70012-1ESP, one per thruster), measures
the current of every channel for the CAN bus, and cuts all thrusters when the kill switch is pulled.

It is a stack of two boards with 4 channels each. Rev 2 replaces the single-board V3.3 and its upper board `V2_atas`
(last version: commit `523d1cb`).

The PROFET channel, the current-sense chain and the 5 V / 3.3 V supply are based on
[dingoPDM-Max](https://github.com/corygrant/dingoPDM-Max) (V1.2 schematic p.2 and p.7-11).

> [!WARNING]
> This board was designed by students for a research vehicle, not by a professional. Use it at your own risk (the
> designers are not responsible for damage or injury). The busbars (BB1 and BB2 on each board) are **mandatory**.
> Rev 2 is checked by simulation only. It is not built or bench-tested yet.

---

## Specifications

| Item | Value |
| --- | --- |
| Battery | 4S Li-ion/LiPo, 16.8 V max (PROFET V<sub>S(NOR)</sub> 6-18 V, abs. max 28 V) |
| Channels | 8 × BTS70012-1ESP, 1 thruster each (OUT1-4 bottom, OUT5-8 top) |
| Design current | 14 A per thruster continuous (112 A total), simulated board max 86 °C at 40 °C ambient with busbars |
| Boards | 2 × 105 × 70 mm (78.4 mm at the ears), 2 layers, 1 oz copper, 1.6 mm, 24 mm apart |
| Busbars | 5 mm copper, VBAT and GND, on the outer face of each board |
| Protection | PROFET only, no fuses |
| Logic | +5 V (K7805-500R3) → +3V3 (LD1117S33), always on |
| Controller | ESP32-S3-Zero (ADC1, 8 channels) → TJA1051T/3 → CAN, 120 Ω termination on the board |
| Current sense | 35.6 mV per A (0.50 V at 14 A) |
| Fault | latched fault reads ≥ 1100 mV; reset = pull the kill for at least 1 s |

---

## Channel Map

| Connector (pin 1 −, pin 2 +) | Net / PROFET | ESP32-S3 pin |
| --- | --- | --- |
| J5 (bottom) | OUT1 / U101 | IO7 |
| J6 (bottom) | OUT2 / U201 | IO8 |
| J7 (bottom) | OUT3 / U301 | IO9 |
| J8 (bottom) | OUT4 / U401 | IO10 |
| J11 (top) | OUT5 / U501 | IO5 |
| J12 (top) | OUT6 / U601 | IO4 |
| J13 (top) | OUT7 / U701 | IO2 |
| J14 (top) | OUT8 / U801 | IO1 |

CAN: TX = IO13, RX = IO11.

| Connector | Pins |
| --- | --- |
| J3, CAN to the Jetson (JST-XH 3p) | 1 GND, 2 CANL, 3 CANH |
| J9 ↔ J10, board link (JST-XH 8p) | 1 GND, 2 KILL, 3 GND, 4 IS5, 5 IS6, 6 IS7, 7 IS8, 8 +3V3 |
| J2, kill switch (XT30) | 1 GND, 2 switched battery + |
| LUG1 / LUG2 (top) | battery + (M6) / battery − (M5) |

---

## Notes

- Open the projects with **KiCad 9**: `bottom/` and `top/`. Saving them in KiCad 10 makes them unreadable for KiCad 9.
- The J9-J10 cable goes pin 1 to pin 1. Check it with a meter before power: a reversed cable connects GND to +3V3.
- Program the ESP32-S3-Zero by USB before you solder it (J3 blocks the USB socket). Later, use TX, RX, GND and the BOOT button.
- Never connect USB and the battery at the same time.
- The other end of the CAN bus needs its own 120 Ω termination.
- The ESP32 firmware is not in this repository yet.
- Gerbers, BOM and pick-and-place are exported from KiCad.
- Other sides:

<p align="center">
  <img src="Images/bottom_outer.png" alt="Bottom board, outer face with busbars" width="49%" />
  <img src="Images/top_outer.png" alt="Top board, outer face with busbars" width="49%" />
</p>
<p align="center">
  <img src="Images/top_inner.png" alt="Top board, parts side" width="49%" />
</p>
