
```
==================================
0x00 |  Packet Type e.g. RGBD (), Matchmaking (), Audio (), Mocap (), LineDrawing, ...
0x01 |   (2 bytes)
==================================
0x02 |  "Reserved Flags"
0x03 |   (2 bytes)
==================================
0x04 |
0x05 |  Source ID, an ID that is unique on the MM server
0x06 |   (4 bytes)
0x07 | 
==================================
0x08 |
0x09 |
0x0a | 
0x0b |  Unix Timestamp (ms), Time message was created
0x0c |   (8 bytes)
0x0d |
0x0e |
0x0f | 
==================================
0x10 |
0x11 |  Sequence ID, auto-incremented number for messages
0x12 |   (4 bytes)
0x13 | 
==================================
0x14 |  Total Parts of this message
0x15 |  (0x01)
==================================
0x16 |  Current message part #
0x17 |  (0x01)
==================================


             PAYLOAD


==================================
```