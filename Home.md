# Zim Web #
###########

Zim Web is a CodeIgniter web application. It runs on the ZeePro Zim 3D printer under lighthttpd and interfaces with the printer as well as some 3rd party does may things.

# License #
###########

The only license found in the source code is MIT. This web application being derived from codeigniter would also then inherit the MIT License. See: [https://www.codeigniter.com/userguide3/license.html](https://www.codeigniter.com/userguide3/license.html).

# Interface #
#############

The zim software connects through a program called `arcontrol_cli`.
The `arcontrol_cli` command is configured to connect to the ramps board on /dev/ttyS1.

Alternately it is possible to connect to the RAMPS board via `arcontrol -b 250000 -p /dev/ttyS1 -d 2000 -s hello -d 100 -r`. Direct serial connections to `/dev/ttyS1` have not yet been tested.

# G-Code #
##########

This section needs allot of work. Feel free to contribute.


| Command                       | G-Code | Params   | Response | Notes            |
| -----------------------------:| ------ | -------- | -------- | ---------------- |
| PRINTERSTATE_GET_EXTRUD       | M1601  | ?        | ?        |                  |
| PRINTERSTATE_SET_EXTRUDR      | T0     | ?        | ?        |                  |
| PRINTERSTATE_SET_EXTRUDL      | T1     | ?        | ?        |                  |
| PRINTERSTATE_GET_TEMPEREXT_R  | M1300  | ?        | ?        |                  |
| PRINTERSTATE_GET_TEMPEREXT_L  | M1301  | ?        | ?        |                  |
| PRINTERSTATE_GET_TEMPEREXT_C  | M1401  | ?        | ?        |                  |
| PRINTERSTATE_GET_ALL_TEMPER   | M1402  | ?        | ?        |                  |
| PRINTERSTATE_SET_TEMPEREXT    | M104   | TEMP     | ?        |                  |
| PRINTERSTATE_GET_CARTRIDGER   | M1602  | ?        | ?        |                  |
| PRINTERSTATE_GET_CARTRIDGEL   | M1603  | ?        | ?        |                  |
| PRINTERSTATE_LOAD_FILAMENT_R  | M1604  | ?        | ?        |                  |
| PRINTERSTATE_LOAD_FILAMENT_L  | M1605  | ?        | ?        |                  |
| PRINTERSTATE_LOAD_PVA_CODE    | P      | ?        | ?        |                  |
| PRINTERSTATE_GET_FILAMENT_R   | M1608  | ?        | ?        |                  |
| PRINTERSTATE_GET_FILAMENT_L   | M1609  | ?        | ?        |                  |
| PRINTERSTATE_RESET_PRINTER    | M1100  | ?        | ?        |                  |
| PRINTERSTATE_START_SD_WRITE   | M28    | DATA     | ?        |                  |
| PRINTERSTATE_STOP_SD_WRITE    | M29    | ?        | ?        |                  |
| PRINTERSTATE_SELECT_SD_FILE   | M23    | ?        | ?        |                  |
| PRINTERSTATE_START_SD_FILE    | M24    | ?        | ?        |                  |
| PRINTERSTATE_DELETE_SD_FILE   | M30    | ?        | ?        |                  |
| PRINTERSTATE_AFTER_UNIN_FILA  | G99    | ?        | ?        |                  |
| PRINTERSTATE_HOMING           | G28    | ?        | ?        |                  |
| PRINTERSTATE_MOVE             | G1     | POS      | ?        |                  |
| PRINTERSTATE_MOVE_BLOCK       | G5     | POS      | ?        | Extruder Control |
| PRINTERSTATE_HEAD_LED_ON      | M1200  | ?        | ?        |                  |
| PRINTERSTATE_HEAD_LED_OFF     | M1201  | ?        | ?        |                  |
| PRINTERSTATE_STRIP_LED_ON     | M1202  | ?        | ?        |                  |
| PRINTERSTATE_STRIP_LED_OFF    | M1203  | ?        | ?        |                  |
| PRINTERSTATE_STEPPER_OFF      | M84    | ?        | ?        |                  |
| PRINTERSTATE_COLDEXTRUDE_E    | M302   | ?        | ?        |                  |
| PRINTERSTATE_POSITION_RELAT   | G91    | ?        | ?        |                  |
| PRINTERSTATE_POSITION_ABSOL   | G90    | ?        | ?        |                  |
| PRINTERSTATE_EXTRUDE_RELAT    | M83    | ?        | ?        |                  |
| PRINTERSTATE_GET_STRIP_LED    | M1614  | ?        | ?        |                  |
| PRINTERSTATE_GET_TOP_LED      | M1615  | ?        | ?        |                  |
| PRINTERSTATE_GET_ENDSTOPS     | M119   | ?        | ?        |                  |
| PRINTERSTATE_GET_SPEED        | M1620  | ?        | ?        |                  |
| PRINTERSTATE_SET_SPEED        | M1621  | V        | ?        |                  |
| PRINTERSTATE_GET_ACCELERATION | M1623  | ?        | ?        |                  |
| PRINTERSTATE_SET_ACCELERATION | M1624  | A        | ?        |                  |
| PRINTERSTATE_GET_COLDEXTRUDE  | M1622  | ?        | ?        |                  |
| PRINTERSTATE_GET_MARLIN_VER   | M1400  | ?        | ?        |                  |
| PRINTERSTATE_RFID_POWER_ON    | M1616  | ?        | ?        |                  |
| PRINTERSTATE_RFID_POWER_OFF   | M1617  | ?        | ?        |                  |
| PRINTERSTATE_GET_RFID_POWER   | M1618  | ?        | ?        |                  |
| PRINTERSTATE_SET_CARTRIDGER   | M1610  | BIN      | ?        |                  |
| PRINTERSTATE_SET_CARTRIDGEL   | M1611  | BIN      | ?        |                  |
| PRINTERSTATE_RAISE_PLATFORM   | M1905  | ?        | ?        |                  |
| PRINTERSTATE_GET_OFFSET_X     | M1661  | ?        | ?        |                  |
| PRINTERSTATE_GET_OFFSET_Y     | M1662  | ?        | ?        |                  |
| PRINTERSTATE_SET_OFFSET       | M1660  | ?        | ?        |                  |
| PRINTERSTATE_POWER_OFF        | G4     | S2 M2002 | ?        | 2s of delay before launching shutdown |
| PRINTERSTATE_LOAD_FILA_PVA_L  | M1626  | ?        | ?        |                  |
| PRINTERSTATE_UNIN_FILA_PVA_R  | M1627  | ?        | ?        |                  |
| PRINTERSTATE_UNIN_FILA_PVA_L  | M1628  | ?        | ?        |                  |
| PRINTERSTATE_GET_POSITION     | M114   | ?        | ?        |                  |
| PRINTERSTATE_GET_CONSUMPTION  | M1907  | ?        | ?        |                  |
| PRINTERSTATE_CHECK_LEFT_SIDE  | M1625  | ?        | ?        |                  |
| PRINTERSTATE_SET_EXT_MULTIPLY | M1663  | INT      | ?        |                  |
| PRINTERSTATE_GET_TEMPER_BED   | M1626  | ?        | ?        |                  |
| PRINTERSTATE_SET_TEMPER_BED   | M140   | ?        | ?        |                  |
