# OpenSoC Fabric: On-Chip Network Generator

## User and Reference Manual

### Packet and Flit Format

TODO: Provide a table outlining each bit field of a packet that the harness generates (makes extensions or the harness easy), and each field of a flit that the router expects.

**Packet format:**
All packet fields are the same width and must be a power of 2
It is currently assumed that packet width is equal to flit payload width

|Packet:              |                |                  |
 ---------------------|----------------|------------------|
| Source Address      |                |                  |
| Destination Address |                |                  |
| Total Length        | Payload Length | Additional Flags |
| PacketID            | Command        | Command Options  | 
| RESERVED   	      |                |                  |
| Payload Phase 0     |                |                  |
|      ...            |                |                  |
| Payload Phase N     |                |                  |


Also tell them how to extend the format if needed. I.e., how to change, add, or move fields.
