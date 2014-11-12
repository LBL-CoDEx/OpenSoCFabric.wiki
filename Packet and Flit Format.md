### Packet and Flit Format

#### Flit Format
These widths are arbitrary and are defined in the top-level parameters.

<div align=center>
	<table>
		<tr>
			<th colspan=2>Flit</th>
		</tr>
		<tr>
			<th>Head</th>
			<th>Body</th>
		</tr>
		<tr>
			<td align=center colspan=2>Packet ID</td>
		</tr>
		<tr>
			<td align=center colspan=2>isTail</td>
		</tr>
		<tr>
			<td align=center>Packet Type</td>
			<td align=center>Flit ID</td>
		</tr>
		<tr>
			<td align=center>Destination</td>
			<td align=center>Payload</td>
		</tr>
	</table>
</div>

When using flits in the network, make sure to use the flit creation modules (*HeadFlit2Flit*, *BodyFlit2Flit*, etc.) to make sure your flit gets generated correctly.

#### Packet Format
All packet fields are the same width and must be a power of 2
It is currently assumed that packet width is equal to flit payload width

<div align=center>
	<table>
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
</div>
