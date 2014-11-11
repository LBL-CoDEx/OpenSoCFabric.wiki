# OpenSoC Fabric: On-Chip Network Generator

## User and Reference Manual

### Interoperability

The current top-level network modules accept flits or packets as inputs. Therefore, the test harness is responsible for generating messages and dividing them into packets with the proper format, and injecting/ejecting them to and from the network respecting credits. The test hardness can also inject directly flits. In upcoming releases of the *OpenSoC Fabric*, the top level modules will implement an AXI4-Lite interface~\cite{Axi} ready-valid interface to accept messages and then divide them into packets and flits in synthesizable hardware, as shown in the figure below.

TODO: Explain how the test hardness can inject packets or flits. Does it set a parameter? Does it instantiate a different top-level module?

![axi](http://socks.lbl.gov/uploads/ffard/OpenSoC/70c32e969c/axi.png)
