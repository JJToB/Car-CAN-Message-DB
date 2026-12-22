## Chassis Data

| Address | Data | Function | Byte1 | Byte2 | Byte3 | Byte4 | Byte5 | Byte6 | Byte7 | Byte8 |
| ------- | ---- | -------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| `180` | `46:01:10:0B:F1:6F:37:FF` | Time | *0x46* | *0x01* | Year | Month | 5B:Day, 3b:Hour | 2b:Hour, 6b:Minute | Second | ?? |
| `188` | `46:0A:F3:62:F6:D4` | Distance | *0x46* | IGN 00/0A | 2B\*1.5748=cm¹ | <- | 2B\*1.5748=cm¹ | <- | - |
| `682` | `46:01:75` | Sensor Temp | *0x46* | *0x01* | /2-40=°C² | - | - | - | - |
| `683` | `46:01:76` | Display Temp | *0x46* | *0x01* | /2-40=°C³ | - | - | - | - |
| `458` | `D3:91:41:41:DF:9B:53:02` | Minute counter | ?? | ?? | ?? | ?? | ?? | ?? | 2B >> 6 = minutes⁵ | <- |
| `68C` | `46:01:6B` | Fuel Level | *0x46* | *0x01* | 94-(X/2)=l⁴ | - | - | - | - |

¹ The two Distance Values in Byte 4+5 and 6+7 might be different wheels as they slightly differ while driving.  
  Cross-check: about 64,000 counts per km over a 30.9 km drive, i.e. about 1.56 cm per count, close to the factor above. The two values summed to the same distance as the speed integrated over time (20.6 km vs. 20.1 km).  
² Outdoor Temperature reported by sensor  
³ Outdoor Temperature shown on display  
⁴ Gas tank level, calculation depends on sensor, sometimes inverted  
⁵ Counts up by one every minute (value of byte 7+8 shifted right by 6). Meaning of the other bytes unknown.


## Engine Data

| Address | Data | Function | Byte1 | Byte2 | Byte3 | Byte4 | Byte5 | Byte6 | Byte7 | Byte8 |
| ------- | ---- | -------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| `4E8` | `46:0F:0C:50:19:0A:02` | Motion | *0x46* | ?? | 2B/4=RPM⁵ | <- | 2B/128=km/h⁵ | <- | Direction¹ | - |
| `4EC` | `46:07:3C:29:00` | Engine Temp | *0x46* | IGN 00/07 | -40=°C | ?? | - | - | - | - |
| `4ED` | `46:02:41:43` | Fuel Injection | *0x46* | IGN² | 2B Injections³ | <- | - | - | - | - |
| `4EE` | `46:03:05:06` | Range | *0x46* | Low-range⁴ | 2B\*0.5=km Range⁶ | <- | - | - | - | - |

¹ 0x01=Stand, Bit2:Moving, Bit3:Reverse. Not sure about the state between standing and moving. Maybe clutch-state etc.  
² 0x00=Ignition Off, 0x02:Engine runnung, 0x03=Ignition On  
³ Number of injections, a value of 0xFFFF are approximately 2 liters at my Z16XEP engine.  
⁴ Low range warning 0x03=OK, 0x00=Low-range  
⁵ Speed only changes in whole km/h. RPM/speed ratios of a 5-speed manual: about 130, 74, 48, 38, 30 RPM per km/h in gears 1 to 5. Byte 7 was 0x02 while driving with the clutch engaged and 0x01 when standing or with the clutch pressed (HSN/TSN 0035/AHG).  
⁶ On an Astra H with HSN/TSN 0035/AHG the value is the range in km **without** the factor 0.5: 295 km and 260 km matched the board computer at the start and end of a 30 km drive. The factor may differ by model year.  
