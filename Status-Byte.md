  
***
When KickSat is orbiting over Earth, it will be chirping periodically. In these chirps, there will be a status byte included, which will hold a value corresponding to a certain state that the satellite could be in.

***
## **States**

- **0x01**: Standby Mode
- **0x03**: Downlinking
- **0x07**: Arming Mode
- **0x0F**: Deploying Sprites
- **0x1F**: 
- **0x3F**: 

## **Flags**

- **0x40**: Low Battery
- **0x80**: Critical Error

## Status Byte
The status byte will consist of one state combined with zero or more flags using the OR operator.

Status Byte = State | Flags