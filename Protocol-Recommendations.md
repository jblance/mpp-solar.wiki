Use `mpp-solar -p /dev/ttyUSB0 --getDeviceId` (replace /dev/ttyUSB0 with correct port for your device) (supported version 0.16.0 or later) to get your device identifier (for non bluetooth devices)

## Protocol Map
| Device ID | Recommended Protocol | Comments |
|--|--|--|
| `PI16:000:00000.27` | `PI16` | |
| `17:058` | `PI17M058` | Model 58 variant of PI17|
| `PI30:023:PIP-5048MK`  | | | 
| `PI30:024:PIP-3024MK` | | |
| `PI30:037:VMIII-5000` | | |
| `PI30:044:MKS2-8000` | `PI30MAX` | |
| `PI30:045:MKS2-6500` | `PI30M045` | Model 45 variant of PI30 |
| `PI30:054:MKS2-5600` | `PI30M054` | Model 54 variant of PI30 |
| EDECOA EM-554A Hybrid Inverter | `PI30` | |

## JKBMS Protocol Map
use `jkbms -p <mac address> -c getInfo` (replace `<mac address>` with correct mac for your device)
| HW Version | SW Version | Recommended Protocol | Comments |
|--|--|--|--|
|  |  | `jk02` | |
| 3.0 | 3.3.0 | `jk04` | |
| 11.XW | 11.26 | `jkv11` | |

## PI30 Model Details Table
| QGMN | QMN |
| -- | -- |
| 001 | PIP-HSE 5K | 
| 002 | PIP-MSE 5K | 
| 003 | PIP-HSE 3K | 
| 004 | PIP-MSE 3K |
| 005 | PIP-1648MSX (LV) |
| 006 | PIP-2424LV-MSD PIP-2424LV-MSD |
| 007 | PIP-2424LV-HS PIP-2424LV-HS |
| 008 | PIP2424MSP PIP2424MSP |
| 009 | PIP2424HSP PIP2424HSP |
| 010 | PIP4024mSP PIP4024MSP |
| 011 | PIP4024HSP PIP4024HSP |
| 012 | PIP5048MS 64V PIP5048MS 64V |
| 013 | PIP5048HS 64V PIP5048HS 64V |
| 014 | PIP5048MS PIP5048MS |
| 015 | PIP5048HS PIP5048HS |
| 016 | ALFA M-5000 ALFA M-5000 |
| 017 | ALFA P-5000 ALFA P-5000 |
| 018 | PIP5048MSD/MST PIP5048MSD/MST |
| 026 | Axpert MLV 5K-48 |
| 037 | VMIII-5000 |
| 044 | MKS2-8000 |
| 045 | MKS2-6500 |
| 054 | MKS2-5600 |