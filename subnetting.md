# Subnetting

Cutting one big network into smaller slices.

| Slash | Slice size | Devices that fit | Mask |
|---|---|---|---|
| /24 | 256 | 254 | 255.255.255.0 |
| /25 | 128 | 126 | 255.255.255.128 |
| /26 | 64 | 62 | 255.255.255.192 |
| /27 | 32 | 30 | 255.255.255.224 |
| /28 | 16 | 14 | 255.255.255.240 |

Bigger slash = smaller slice. Each step cuts it in half.

## Which slash do I use?
- **I have a mask:** find it in the table, or do 256 minus the last number. 256 - 224 = 32, so it's a /27.
- **I have a number of devices:** pick the smallest slice that fits. 25 computers = /27. Leave room for the gateway and growth.

## Which slice is an address in?
Count by the slice size. For /27, count by 32s:
0, 32, 64, 96, 128, 160, 192, 224

10.20.5.100 is in the slice from 96 to 127.

## Reserved addresses
- **First:** the network's name
- **Last:** the broadcast, one less than where the next slice starts
- Devices and gateways can't use either one

## Can they talk?
- **Same slice:** yes, directly
- **Different slices:** only through the gateway
- A computer must be in the **same slice as its gateway**

## Real example
One PC can't get online, but everyone else can.
- IP 10.20.5.100, mask 255.255.255.224, gateway 10.20.5.65
- The PC is in 96-127 and the gateway is in 64-95
- **Fix:** give the PC an address from 66 to 94, or set it to automatic
