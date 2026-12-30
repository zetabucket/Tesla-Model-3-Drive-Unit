# Tesla-Model-3-Drive-Unit

**This is a supply chain optimization fork of [damienmaguire/Tesla-Model-3-Drive-Unit](https://github.com/damienmaguire/Tesla-Model-3-Drive-Unit). Its purpose is to improve parts availability, with no intentional design changes.** See [Changes in this fork](#changes-in-this-fork).

## Changes in this fork

The only hardware change is a second JLCPCB BOM for the V3.2 board: [`M3DUBoard_V3_2_BOM_JLC_ALT.xls`](Design/M3DU_BoardV3_2/Production/M3DUBoard_V3_2_BOM_JLC_ALT.xls). The schematic, PCB layout, Gerbers, placement file and original BOM are unchanged.

**Status: not yet built or tested with the ALT BOM.** The effects below come from datasheets, distributor listings and the design files.

### Delta from the original BOM

| Parts | Qty per board | Original | ALT BOM | What it means |
|---|---:|---|---|---|
| C283, C290, C298 | 3 | 3.3uF 100V X7R (C1021607) | **4.7uF** 100V X7R (C784101) | **Value change.** Smooths the high-side gate supplies. Expect slightly less ripple and a slower charge at start-up. Check supply start-up on the first board. |
| Q5, Q6, Q8, Q15, Q19, Q25 | 6 | NJVMJD128T4G, 120V, automotive (C556442) | MJD127T4G, **100V**, not automotive (C111639) | **Lower rating.** The original BOM names both the 100V 127 and the 120V 128 type, and the schematic uses the 127. These parts should see about 20V. |
| C128 | 1 | 200pF X7R 10% (C1724) | 200pF NP0 5% (C520004) | Sets the gate supply switching frequency, which should vary less with temperature. |
| Q2, Q3, Q4, Q7, Q9, Q20 | 6 | BC857BT-7-F (C507908) | BC857BT-TP (C19984525) | Different manufacturer, same main ratings. |
| R3, R135, R137, R222, R223, R329 | 6 | 82K 5% (C174656) | 82K 1% (C5121554) | Tighter tolerance, same 500mW and 200V ratings. |
| R134, R211, R229, R246, R327 | 5 | 75K 1% 330mW (C351890) | 75K 1% 500mW (C5126068) | More power margin. The HV voltage reading should not change. |
| R339 | 1 | 4K7 5% (C621100) | 4K7 1% (C422086) | Tighter tolerance, same 750mW rating. |
| U33 | 1 | ACPL-M49T-000E, tube (C17448737) | ACPL-M49T-560E, reel (C17312042) | Same optocoupler with an added insulation certification option. |

Unchanged: U5 (ACPL-M49T-000E, 1 per board) and U291-U293, U301-U303 (STGAP1BSTR, 6 per board).

### What to watch for

- **Automotive use:** MJD127T4G is not the automotive-qualified version. Consider NJVMJD127T4G or NJVMJD128T4G for a vehicle build.
- **Stock:** on 2026-12-26, JLCPCB was short 1 ACPL-M49T-000E and 2 STGAP1BSTR for a 5-board order. Check again before ordering.
- **Placement:** check part rotations in the JLCPCB preview, since replacement parts can have a different reference orientation.
- **First power-up:** use a current-limited 12V supply with no high voltage connected. The low-side gate supply (`LS_+V`) should settle near 20V.

### Also check (not changed by this fork)

- **Current sensors U30 and U40** are not in either JLCPCB BOM, so they must be bought separately. The schematic value is MLX91209LVA-CAA-000, which ships at 50mV/mT, but the schematic note calls for 7.3mV/mT, which is the -002 version. The wrong version would cut the measurable current range to roughly one seventh.
- **HV sensing** is accurate to about 470V DC, from the 375K/1.6K divider and the 2V nominal input of U31. This is calculated, not measured.

## About the board

Open Source logic board for the Tesla Model 3 rear drive unit. PCB Files in DesignSpark 9 and Kicad 8 format.Based on the inverter designed by Johannes Heubner using FOC control.
<br>
![Screenshot from 2025-01-08 18-51-52](https://github.com/user-attachments/assets/b7f1be79-28bd-49b1-98d1-5fdaf6de3171)

<br>
13/03/20 : Added CAN logs from both CAN busses from the rear drive unit inverter powered on the bench.

04/05/20 : Added pdf schematic and board layout for the V1 logic board design. Untested as of this date. Given recent developments the design files will not be released at this time. For more information see : <br>
https://openinverter.org/forum/viewtopic.php?f=10&t=575


26/07/20 : After initial testing of V1 in a rear drive unit inverter some issues were found. V2 now released. Changes :

-Added resolver signal preconditioning circuit. Resolver signal needs to be amplified to 1v p-p and offset to 1.6v before feeding to the Tesla resolvver power amp.

-Added opamp to combine differential HV voltage measurement to unipolar.

-Deleted Tagconnect Jtag.

-Added 3v3 pin for single wire programming via st-link.

-Added solder jumper for optional single 5v power supply.


Please note design source files will be only available via Patreon for a period of time:

https://www.patreon.com/evbmw

02/10/20 : V2 board now fully tested in an M3 Rear drive unit and working very well on the bench.
<br>At this time I have decided to do a full opensource release of all design sources:)
<br>More updates and video to following including testing in a M3 front DU.

18/11/20 : Uploaded spreadsheet work in progress for mapping the pin assignments of the TMS320F28377D MCU.

21/11/20 : Discovered an eeprom on the back of the pcb. Logic analyser captures uploaded. All logic analyser captures made using Saleae logic. Free software available here :https://www.saleae.com/downloads/

02/12/20 : Big thanks to Colin Kidder (https://github.com/collin80) for the explanation of the STGAP1AS SPI gate driver traffic. PDF uploaded to the Gate SPI folder.

11/12/20 : Big thanks again to Colin Kidder (https://github.com/collin80) for the explanation of the TLF SPI power supply traffic. PDF uploaded to the TLF SPI folder.

08/02/21 : We have a new modboard : https://vimeo.com/509198907

08/05/21 : Added V3 modboard pdf schematic and board layout. Turns out Mr.Musk almost made a fool of me....again! 

18/10/21 : Added design files for USB to JTAG adapter board.

19/03/23 : Add first temp sensor calibration data

30/03/23 : Running : https://vimeo.com/809120859

15/08/24 : Added a very early schematic of the gate driver section for use in the PCB replacement project.

24/10/24 : Updated schematic of the gate driver power supply section for use in the PCB replacement project.

17/01/25 : Updated schematic and PCB layout to latest "complete" V1 version.

07/05/25 : First prototypes undergoing test.


![board_jlc_powerup](https://github.com/user-attachments/assets/40a378ad-6385-4834-8268-7bbb4e7ee89f)

28/05/25 : Testing continues. First motor spins :

https://youtu.be/JKbsiIRJ8mo


29/09/25 : V2 board now runs on HV : https://vimeo.com/1122427765

Added V3 Schematic and board layout.

26/10/25 : The V3 works. https://youtu.be/QYh9N8k0tf8

18/11/25 : First in car tests : https://youtu.be/6yrDDHRgUPQ also added pinout diagram.

03/12/25 : Updated 30 pin connector pinout and added a DXF of the OEM board derived from a laser scan.



01/02/26 : Uploaded V3.2 schematic and pcb layout. First order of boards on the way!

26/02/26 : Added capture of the gate driver SPI from a Model 3 front drive unit inverter.

28/02/26 : V3.2 board now undergoing testing.
![V32_1](https://github.com/user-attachments/assets/f091fabf-dc45-443f-85fa-59875a56430a)

07/03/26 : I have made the decision to fully opensource the V3.2 design. Almost six years of work in here by myself and others so please respect that.

09/04/26 : An amazing contribution : https://github.com/jrbe/Tesla-Model-3-Current-Sensor-Block
           Prototypes on order.
