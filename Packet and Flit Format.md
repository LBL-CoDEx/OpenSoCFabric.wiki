### Packet and Flit Format

TODO: Provide a table outlining each bit field of a packet that the harness generates (makes extensions or the harness easy), and each field of a flit that the router expects.

**Packet format:**
All packet fields are the same width and must be a power of 2
It is currently assumed that packet width is equal to flit payload width

<table>
	<tr>
		<th colspan=3>Packet</th>
	</tr>
	<tr>
		<td colspan=3>Source Address</td>
	</tr>
	<tr>
		<td colspan=3>Destination Address</td>
	</tr>
	<tr>
		<td>Total Length</td>
		<td>Payload Length</td>
		<td>Additional Flags</td>
	</tr>
	<tr>
		<td>Packet ID</td>
		<td>Command</td>
		<td>Command Options</td>
	</tr>
	<tr>
		<td colspan=3>RESERVED</td>
	</tr>
	<tr>
		<td colspan=3>Payload Phase 0</td>
	</tr>
	<tr>
		<td colspan=3>...</td>
	</tr>
	<tr>
		<td colspan=3>Payload Phase N</td>
	</tr>
</table>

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
