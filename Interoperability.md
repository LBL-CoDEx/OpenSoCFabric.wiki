### Interoperability

The current top-level network modules accept flits or packets as inputs. Therefore, the test harness is responsible for generating messages and dividing them into packets with the proper format, and injecting/ejecting them to and from the network respecting credits. The test hardness can also inject directly flits. In upcoming releases of the *OpenSoC Fabric*, the top level modules will implement an AXI4-Lite interface interface to accept messages and then divide them into packets and flits in synthesizable hardware, as shown in the figure below.

<div align=center>
	<img src=media/NoC-Abstract.png height=50% width=50% alt="OpenSoC Fabric Abstract Diagram">
</div>

[NoC-Abstract]: media/NoC-Abstract.png "OpenSoC Fabric Abstract Diagram"
