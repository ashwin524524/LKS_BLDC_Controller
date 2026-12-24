A low cost, accessible FOC motor controller for small robotics applications. Rated for ~50v and 40A. 

## Assembly and ordering

Use [esc_lcsc_bom.csv](esc_lcsc_bom.csv) as the master BOM. Each board needs
46 components. T1 and T2 are wire pads. H1 and H2 are mounting holes.
The [archived subsystem lists](archive/subsystem-boms/) duplicate parts in
the master BOM and should be excluded from order totals.

**C1 and Q1–Q6 are supplied separately.** Fit the purchased DC-link capacitor
to the existing 5 mm footprint. Check its polarity and voltage rating before
applying power. The six purchased IRLZ44N MOSFETs cover one board.

The [one-board LCSC import](lcsc_import_1_board.csv) covers 39 components
across 20 part numbers. Both imports exclude C1 and Q1–Q6.

C13 is a [100 nF 0603 X7R capacitor](https://www.lcsc.com/product-detail/C14663.html)
from U3 pin 4 (RSTN, also J1 pin 10) to -BATT. It uses the same footprint as C6.
See [Linko Table 3-6](https://www.lksmcu.com/static/upload/file/20230113/LKS32MC03x_6N_Datasheet_EN_v2.78.pdf#page=38).

## Five-board build

The [five-board import](lcsc_import_5_boards.csv) covers 195 placements
across 20 part numbers. Allow five separately sourced C1 capacitors and
30 MOSFETs for the full build. The [pack-rounded order](lcsc_order_5_boards.csv)
includes 50 each of D1 and C13 for five placements each. See the
[price estimate](lcsc_5_board_pricing.csv).

D1 uses the [Everlight 19-217/GHC-YR1S2/6T](https://www.everlighteurope.com/custom/files/datasheets/DSE-0025583.pdf#page=6).
**Align the cathode mark with PCB pad 1.** Everlight numbers the cathode 2
and the anode 1. KiCad pad 1 connects to R22 and pad 2 to G_VDD.
The 1.6 × 0.8 mm body fits the 0603 hand-solder footprint. At nominal
12 V with 4.7 kΩ the expected current is about 2 mA. Verify brightness
on the first assembly.

U3 uses five [LKS32MC034SF6Q8B chips](https://www.lcsc.com/product-detail/C5279062.html)
per batch. Linko LKS32MC03x 6N v2.89 sections 3.1.6 and 3.1.7 show the same
pin positions for the functions used here. The QFN-40 footprint is unchanged.
Exposed pad 0 maps to KiCad pad 41 on -BATT. Pins 16 and 27 remain on G_VDD,
18–26 and 28–30 retain the three gate and bootstrap groups, and 31–34 retain
both current-sense inputs. Pin 33 remains OPA1_IN. Check firmware and PWM
configuration on hardware before running the motor.
