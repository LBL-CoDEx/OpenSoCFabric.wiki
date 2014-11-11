### Packet and Flit Format

TODO: Provide a table outlining each bit field of a packet that the harness generates (makes extensions or the harness easy), and each field of a flit that the router expects.

**Packet format:**
All packet fields are the same width and must be a power of 2
It is currently assumed that packet width is equal to flit payload width

<table width=75% align=center>
	<tr>
		<th colspan=3>Packet</th>
	</tr>
	<tr>
		<td colspan=3 align=center>Source Address</td>
	</tr>
	<tr>
		<td colspan=3 align=center>Destination Address</td>
	</tr>
	<tr>
		<td align=center>Total Length</td>
		<td align=center>Payload Length</td>
		<td align=center>Additional Flags</td>
	</tr>
	<tr>
		<td align=center>Packet ID</td>
		<td align=center>Command</td>
		<td align=center>Command Options</td>
	</tr>
	<tr>
		<td colspan=3 align=center>RESERVED</td>
	</tr>
	<tr>
		<td colspan=3 align=center>Payload Phase 0</td>
	</tr>
	<tr>
		<td colspan=3 align=center>...</td>
	</tr>
	<tr>
		<td colspan=3 align=center>Payload Phase N</td>
	</tr>
</table>

Also tell them how to extend the format if needed. I.e., how to change, add, or move fields.
