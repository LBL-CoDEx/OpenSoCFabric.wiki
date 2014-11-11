# OpenSoC Fabric: On-Chip Network Generator

## User and Reference Manual v1.0

### Abstract
This document explains the use and the internal architecture of the *OpenSoC Fabric* on-chip network generator, a parameterizable and powerful on-chip network generator for evaluating future large-scape chip multiprocessors and SoCs. *OpenSoC Fabric* leverages a new hardware DSL, Chisel, which contains powerful abstractions provided by its base language, Scala, and generates both software (C++) and hardware (Verilog) models from a single code base. The *OpenSoC Fabric* infrastructure is modeled after existing state-of-the-art simulators, offers large and powerful collections of configuration options, and is open-source with object-oriented design and functional programming to make functionality extension as easy as possible. This manual does not provide a tutorial on Chisel, which is left to online resources dedicated to this purpose. *OpenSoC Fabric* is released open-source under a Modified BSD license, to allow anyone to edit the code and contribute back. Being an open-source project, *OpenSoC Fabric* relies on collaborative effort. For more information, please refer to our [website](http://opensocfabric.lbl.gov/).

TODO{table of contents and figures}

### Authors

**Farzad Fatollahi-Fard, David Donofrio, George Michelogiannakis, John Shalf**

Lawrence Berkeley National Laboratory, 1 Cyclotron Road, Berkeley, California 94720

Contact : http://opensocfabric.lbl.gov/contact.php

### High-Level Overview

*OpenSoC Fabric* is an on-chip network generator designed be hierarchical, modular, and high parameterizable. It aims to provide a complete and powerful on-chip network generator with the end goal of using it to design a complete an open-source SoC. *OpenSoC Fabric* consists of a hierarchy of classes, using Scala's object-oriented constructs. Each class (e.g., router) has an abstract definition which includes all the input and output ports as well as functionality common to all child classes. Child classes then define specific attributed and functionality. In addition, the interface between classes is standardized. This way, users wishing to extend or replace modules may easily do so by using principles of object-oriented programming. Each module also takes a list of parameters at the time of instantiation to set numeric values to internal variables. An overview of the hierarchy of classes is shown in figure \ref{figure:hierarchy}. Figure\ref{figure:datapath} is an abstract diagram to show the modules that that flits traverse from the time they enter the network until they exit.

![Module hierarchy of OpenSoC Fabric. Each module's common attributes and I/O ports are defined in an abstract class. The interface between modules is standardized.\label{figure:hierarchy}](http://socks.lbl.gov/uploads/ffard/OpenSoC/fc03d634c9/hierarchy_diagram.jpg)
![An abstract view of the modules flits traverse from the time they enter the network until they exit\label{figure:datapath}](http://socks.lbl.gov/uploads/ffard/OpenSoC/1da561f1be/modules.jpg)

![A 2D 4x4 mesh. Every router is connected to its four neighbors.\label{figure:mesh}](http://socks.lbl.gov/uploads/ffard/OpenSoC/588225891b/mesh.png)
![A 2D 4x4 flattened butterfly topology. Every router is connected to every other router in the same row or column.\label{ffly}](http://socks.lbl.gov/uploads/ffard/OpenSoC/d7180eaefe/flfy.png)

*OpenSoC Fabric* implements state-of-the-art wormhole flow control using pipelined input-queued routers with and without virtual channels (VCs)~\cite{VC}, and separable allocators with round-robin arbiters. In addition, a mesh and a flattened butterfly~\cite{ffly} topologies are provided that support concentration, shown in figures \ref{figure:mesh} and \ref{figure:ffly}, each with dimension-order routing (DOR). While we have plans to extend the functionality of this infrastructure, we rely on the contributions of users to make this tool more comprehensive. *OpenSoC Fabric* also includes a test harness (testbench) which generates and injects packets, and also ejects packets from the network. The test harness also defines whether compiling *OpenSoC Fabric* using Chisel will generate C++ or Verilog, as shown in figure 1.

![chisel](http://socks.lbl.gov/uploads/ffard/OpenSoC/34d689d1d3/chisel.png)

\george{Replace with section numbers}
This manual is organized as follows: Section~\ref{section:using and compiling opensoc fabric} explains how to compile and use this infrastructure, including an overview of the test harness with emphasis on statistics and traffic patterns. Section~\ref{section:parameters} explains each parameter passed from the top-level module below the hierarchy. Section~\ref{section:internal architecture} outlines the functionality, input and output interface, as well as the structure of each module. Section~\ref{section:interoperability and future plans} provides a brief overview of our immediate plans, especially as they relate standardized interfaces to provide to interoperability with other IP blocks in the context of designing a complete SoC. Finally, section~\ref{section:license} contains the license legal text.

### Using and Compiling OpenSoC Fabric

TODO

*OpenSoC Fabric* can be downloaded from our [github] (https://github.com/LBL-CoDEx/OpenSoCFabric) page.  In addition to our scala code, you will first want to install [Chisel.](https://chisel.eecs.berkeley.edu/)  Once Chisel is installed you can navigate to the *hardware/* folder in the OpenSoC git repo.  By default, OpenSoC is configured to a 2x2 Mesh Network with wormhole routing and a concentration of one.  To run a simple random flit injection test with a 100% injection rate simply execute the following command in the *hardware/* folder:
*sbt "run --harnessName OpenSoC_CMeshTester_Random --moduleName OpenSoC_CMesh_Flit"*

By default, OpenSoC will build the C++ model of the network for simulation on your local machine.  Depending on the speed of your machine this test should complete in about a minute.  Once complete, you will find a .vcd file in the *hardware/* folder that is viewable with any vcd viewer (such as [Scansion](http://www.logicpoet.com/scansion/) or [GTKwave.](http://gtkwave.sourceforge.net/))
If you would prefer a Verilog model, rather than the C++ model, then adding the *--buildVerilog* command line option will build a verilog model of your network rather than the C++ model.

Currently we have the following tests available:
* **Random Flit with variable injection rate:** This test will inject flits with a random destination at a controlled injection rate set by the command line argument *--injRate <Rate>* where *Rate* is an integer representing the desired injection rate percentage.  An example of this test with a 50% injection rate is:

*sbt "run --harnessName OpenSoC_CMeshTester_Random_VarInjRate --moduleName OpenSoC_CMesh_Flit --injRate 50"* 

* **Neighbor Pattern with variable injection rate:** This test will inject flits with a neighboring router as a destination at a controlled injection rate set by the command line argument *--injRate <Rate>* where *Rate* is an integer representing the desired injection rate percentage.  An example of this test with a 50% injection rate is:

*sbt "run --harnessName OpenSoC_CMeshTester_Neighbor_VarInjRate --moduleName OpenSoC_CMesh_Flit --injRate 50"* 

* **Random Packet with 100% injection rate:** This test demonstrates OpenSoC's use of packets vs. flits and will inject packets into the network with a random destination.  This test will drive all network ports to saturation. The command line below will run this test:

*sbt "run --harnessName OpenSoC_CMeshTester_Random --moduleName OpenSoC_CMesh"*

* **Statistics collected from tests:** All of the above tests will generate three .csv files in the *hardware/* folder: channelUtilOut.csv, latency.csv, and routerUtilOut.csv.  These values can be plotted using the included statPlot.py; you will need to have [numPy](http://www.numpy.org/) installed.  Example output plots of flit latencies and router utilization are shown below.  Latencies are collected within the tester while router utilization is collected through the use of a probe *(hardware/src/main/scala/busprobe.scala)* which monitors channel and router utilization.

If you would like to add additional tests, or your own modules, you can specify these on the command line by adding your test and/or module to *hardware/src/main/scala/main.scala.*  You will find two switch statements which create a modules and test harnesses.  You will need to edit these statements to include your module or test harness.  The text string in each *case* statement much match exactly the harnessName or moduleName argument passed in on the command line.




Caption for figures: Packet latency and router utilization statistics for a 3x1 wormhole network using the functional (C++) model.

![router_utilizations](http://socks.lbl.gov/uploads/ffard/OpenSoC/e17e8ff3ee/router_utilizations.png)

![packet_latencies](http://socks.lbl.gov/uploads/ffard/OpenSoC/455c7476d2/packet_latencies.png)

The two figures above show packet latency and router utilization statistics for a simple 3$\times$1 wormhole network using the functional (C++) model.
Through this process we gained confidence in our ability to quickly generate both functional and RTL models,
an use them for software simulation and hardware emulation with little effort.

For the instantiation figure it would be good to place the relevant part of the code that instantiates the network in the tester. This is to show where its all done and how parameters are passed down.

```scala
class MyOpenSoCFabric(NumPorts: UInt) extends OpenSoCFabric {
	val io = new Bundle {
		val Ports = Vec.fill(NumPorts) ( new AXI() )
	}
	
	val myInterfaces = Vec.fill(NumPorts){
		Module ( new NetworkInterface(NumPorts) )
	}
	val myInjectionQs = Vec.fill(NumPorts) {
		Module ( new InjectionQ() )
	}
	val myTopo = Module( new Topology(NumPorts) )
	val myEjectionQs = Vec.fill(NumPorts) {
		Module ( new EjectionQ() )
	}
	for (i <- 0 until NumPorts-1) {
		io.Ports(i) <> myInterfaces(i).io.AXIPort
		myInterfaces(i).io.OutChannels <> myInjectionQs(i).io.In
		myInjectionQs(i).io.Out <> myTopo.io.InChannels(i)
		myTopo.io.OutChannels(i) <> myEjectionQs(i).io.In
		myEjectionQs(i).io.Out <> myInterfaces(i).io.InChannels
	}
}
```

### User Parameters

This section contains a list of all parameters currently passed down to the top level network module when instantiated in the test harness. The top-level module is the module which instantiates a topology class and the injection/ejection queues. There are currently two options: "OpenSoC_CFlatBfly" to instantiate a flattened butterfly and "OpenSoC_CMesh" for the concentrated mesh. This section is relevant to users who want to configure the network among the existing functionality without editing code. This list does not include parameters that are specific to lower-level modules (such as the arbiter), which are calculated and set by higher-level modules (such as the router).

* **TopologyDimension**: This is the dimension for the topologies that have this parameter. For example, a 1D mesh would be a single row. A 2D mesh would be a square.
* **RoutersPerDim**: This is a Chisel vec (synthesizable vector) that should have as many elements as the topology has dimensions. Each field defines the number of routers in that dimension. For example, the first field of this vec defines the number of routers in the first dimension.
* **Concentration**: The number of endpoints (injection and ejection queues) that connect to each router.
* **queueDepth**: The queue size of the input buffers in each router. TODO Injection queues?
* **numInputVCs**: This sets the number of virtual channels in each input port for the VC router. TODO: Fbfly ignores this.
TODO: I also noticed the injection (or input I'm not sure) queue has two parameters: inputVCs and VCs. Are those user visible? What is the difference?
* **Topology**: Which of the available topologies is instantiated is controlled by the top-level module that the test harness instantiates. "OpenSoC_CFlatBfly" will construct a flattened butterfly whereas "OpenSoC_CMesh} will construct a CMesh.
* **RoutingFunction**: The routing function is currently set by the top-level module when instantiating the topology. For example, "OpenSoC_CFlatFly" needs to set the parameter "rfCtor" to the "CFlatFly" topology class to the value of "CFlatBflyDOR" for dimension-order routing. TODO This may change.
* **Router**: TODO This may change as well.
* **Allocator**: TODO This may change as well.
TODO Dave of Farzad please check I understood the parameters correctly below:
* **packetWidth**:
* **flitWidth**: The bit width of flits. Currently no phits are supported. Therefore, all flits are transmitted over the channel in a single cycle.
* **packetMaxLength**: The maximum number of flits a packet can consist of.
* **packetIDWidth**: The number of bits for the packet ID field in each flit.
* **flitIDWidth**: The number of bits for the sequence number in each flit. Flit 0 is the head flit of the packet, flit 1 is the first body flit, etc.
* **packetTypeWidth**: The number of bits for the packet type (e.g., request and reply) field in the head flit.
* **payloadWidth**: The number of bits that carry payload in each non-head flit.
* **destCordDim**: The number of coordinates that make up a destination field. For a 2D network, there are two coordinates (X and Y).

TODO Expose routing function choice as parameter, router, allocator as user parameters.

### Internal Architecture

*OpenSoC Fabric* consists of a hierarchical collection of modules, as previously shown in section "High-level overview". Instantiating the top-level module will instantiate the specified topology and all required other modules (such as routers and allocators), with the specified parameters. Some lower-level modules expect parameters that are not expected by the top-level module. In those cases, the instantiating module is responsible for deriving the desired values from user-specified parameters. For example, VC allocators in routers calculate the number of output VCs to allocate based on the number of output ports and VCs. The input and output ports between modules is well defined to allow easy replace of existing modules with new ones. For example, the following is the abstract Allocator module defining qualities and I/O ports common to all allocators; the child classes then implement speicifc functionality.

```scala
abstract class Allocator(parms: Parameters) extends Module(parms) {
	val numReqs = parms.get[Int]("numReqs")
	val numRes = parms.get[Int]("numRes")
	val arbCtor = parms.get[Parameters=>Arbiter]("arbCtor")
	val io = new Bundle {
		val requests = Vec.fill(numRes) { Vec.fill(numReqs){ new RequestIO }.flip }
		val resources = Vec.fill(numRes) { new ResourceIO }
		val chosens = Vec.fill(numRes) { UInt(OUTPUT, Chisel.log2Up(numReqs)) }
	}
}

class SwitchAllocator(parms: Parameters) extends Allocator(parms) {	
	// Implementation
}
```

In addition, for each module there is an abstract implementation that includes the inputs, outputs, and functionality that is common to all child modules of that type. For example, the allocator abstract module defines the necessary input and output ports, as shown in Figure.~\ref{figure:abstract-allocator}. Specific allocator implementations, such as separable allocators, are defined as child modules that inherit those set of inputs and outputs, and implement the necessary functionality.

All lower-level modules also include unit testers to aid development of new modules. Those unit testers should be used to verify functionality before integrating with the network. Unit testers may need to be extended or modified depending on what exactly needs to be tested in each module.

This section goes into more detail for each specific module:

* **Arbiter**: The arbiter class takes a variable number of requests and grants one of them each cycle. Only a single grant is generated because it is assumed that there is a single resource to arbitrate for. Arbiters are used as building blocks for some types of allocators. Requests also have a separate lock input that, when asserted, maintains the grant to that requestor.

*Child classes*: RRarbiter: This implements a round robin arbiter. Once the grant is released from a requestor, the next requestor in order gets priority.

* **Allocator**: The allocator class grants a variable number of resources to a variable number of requestors. Resources can be VCs to implement a VC allocator, or output ports for a switch allocator. Each resource also has an input to specify whether it is eligible (ready) to be allocated. Finally, requestors that previously received a grant may lock the resource such that the allocator does not grant it to another requestor. This is used to ensure that the VC allocator does not grant an output VC to another packet before the previous one is completely transmitted to the output.

*Child classes*: IFSeparableAllocator(TODO): This child allocator class implements an input-first separable allocator with round-robin arbiters (RRarbiter).

* **FlitCommon**: This class defines the fields that are common to all types of flits. This includes the packet ID field and a bit to denote if this flit is tail or now.

*Child classes*: HeadFlit, BodyFlit. These two classes define fields specific to head and then body flits. For example, head flits contain destination information and body flits contain payload.

TODO: There is also a "flit" class that is independent and uses bitunion. I assume that is deprecated? If "flit" is the correct one the text above should be changed to reflect it. If both are used it should be explained.

* **Credit**: This class defines a credit and the fields it contains.

* **Channel**: This class defines a channel. Channels transport flits to one direction and credits to the opposite direction.

* **InputPacketInterface**: This class implements synthesizable hardware to divide packets into the appropriate number of flits. It is used with test harnesses that inject packets into the network. It uses an instance of the class "PacketToFlit".

* **InputToFlit**: This is an abstract class that takes a data structure as input and generates a collection of flits.

*Child classes*: PacketToFlit: This module takes a packet as parameter and divides it into flits of the appropriate format. It consists of a FSM and a packet queue. It also contains two functions: one to create a body flit and one to create a head flit.

* **InjectionChannelQ**: This module implements an injection queue which receives flits from the network endpoints (traffic sources) and injects them to the attached router respecting credits. The queue has a single produces and a single consumer. Flits are sent to the consumer when credits are available.

* **RouterRegFile**: This implements a register file used by the router to store head flit information to perform allocation and routing while the head flit itself resides in the input queue.

* **Switch**: Implements a mux-based crossbar of variable inputs and outputs. Currently tri-state implementations are unsupported by chisel.

![A diagram of the VC router.\label{figure:vcrouter}](http://socks.lbl.gov/uploads/ffard/OpenSoC/0d7b462ae1/VCRouter.jpg)

* **Router**: The router abstract class only defines the set of input and output flit channels that all routers must take.

*Child classes*: WormholeRouter, VCRouter. A diagram of the VC router is shown in figure~\ref{figure:vcrouter}. The red injection and ejection queues are at the network boundaries and thus not inside the router. Incoming flits are stored in input queues. Input queues are divided per VC. Each input VC queue stores state for the flit at its head with the pipeline stage it is currently in, as well as the chosen output and range of eligible VCs provided by the routing function (there is one routing function instance per input VC).

The router includes one VC allocator that performs allocation for "input ports" x "VCs" requestors and "output ports" x "VCs" resources. Therefore, each output VC is a separate resource and can get allocated independently. VCs are assigned (locked) to packets until the entire packet has left the input VC. This is to prevent interleaving of packets inside the same VC. The switch allocator performs an allocation for the same "input ports" x "VCs" requestors but only "output ports" resources. That is because the switch is a shared physical resources and only one flit may depart an input in any given cycle even if there are multiple eligible flits in the same input (but different VCs).

At the output side of the router there is a set of pipeline registers. Routers use credit-based flow control. Flits departing an input VC generate a credit to the previous router to signify that a slot in the specified VC was just made available. Arriving credits increase the credit count for a given output VC (output VCs correspond to input VCs of the next router). Output VCs with a zero credit count are ineligible to receive flits to prevent buffer overflow.

Currently, once packets reach the head of their input VCs they spend one cycle to route, one cycle to get allocated a VC (assuming no contention), one cycle to allocate the switch, one then one cycle to traverse the switch and get stored into the output registers so that they can traverse the channel.

The wormhole router is similar to VCRouter but lacks VCs. As such, it doesn't have the VC allocation pipeline stage.

TODO: The names of the router classes above may be different after the merge. I suppose we will have a VC router and a wormhole router? A wormhole router can be the special case of the VC router when VC = 1, but in that case we'd have to remove the VC allocation pipeline step automatically.

* **RoutingFunction**: A routing function receives the necessary information from a head flit (because that contains the destination information) and returns a range of eligible output ports and output VCs for the packet the head flit belongs to. Routing is performed only for the head flit of a packet since body flits follow the same route.

*Child classes*: CMeshDOR, CFlatBflyDOR. Each child class is specific to a topology. CMeshDOR implements dimension-order routing for the concentrated mesh. CFlatBFlyDOR implements dimension-order routing for the flattened butterfly. Dimension-order routing exhausts all hops in one dimension before switching to the next. In a 2D mesh, this means a packet will perform all of its hops in the X dimension before taking hops in Y. Because this routing is inherently deadlock free because it prevents cyclic dependencies, packets are eligible for all VCs regardless of type.

* **Topology**: The topology class contains all routers and channels, and is responsible for connecting routers and channels correctly. Every topology contains a convention the routing function for that topology must be aware of. That's because output channels are stored in a vector inside each router. Therefore, if the channel with the lowest index connects to the local endpoint (ejects from the network), the routing function must be aware of that convention. Our current topologies connect injection/ejection channels to the lowest index input and output ports. The rest of the identifiers are assigned in dimension order, starting from positive directions. For example, the output channel that connects to a router with a greater X dimension (e.g., from router 0,0 to 1,0) has an index of 2 in the vector, the output channel that connects to a router with a lower X has an index of 3, etc.

The topology class also acts as an interface of the network and traffic generation. The topology exposes injection and ejection channels that the top-level module uses to inject and eject traffic. Finally, the topology class may contain some statistics counters.

*Child classes*: CMesh, CFlatFly: The CMesh topology class instantiates a concentrated mesh of any dimension. CFlatFly implements a concentrated flattened butterfly of any dimension. As specified in the "user parameters" section, the routers per dimension in each of the two topologies need not be the same. In other words, the topologies do not have to be square. The CMesh connects every router to its adjacent neighbors, as shown in figure~\ref{figure:mesh}. CFlatFly connects every router to every other router that shares at least one dimension. In the case of a 2D flattened butterfly which is shown in figure~\ref{figure:ffly}, every router connects to every other router in the same row and in the same column.

TODO Mention bitunion?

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

### Interoperability

The current top-level network modules accept flits or packets as inputs. Therefore, the test harness is responsible for generating messages and dividing them into packets with the proper format, and injecting/ejecting them to and from the network respecting credits. The test hardness can also inject directly flits. In upcoming releases of the *OpenSoC Fabric*, the top level modules will implement an AXI4-Lite interface~\cite{Axi} ready-valid interface to accept messages and then divide them into packets and flits in synthesizable hardware, as shown in the figure below.

TODO: Explain how the test hardness can inject packets or flits. Does it set a parameter? Does it instantiate a different top-level module?

![axi](http://socks.lbl.gov/uploads/ffard/OpenSoC/70c32e969c/axi.png)

### Future Plans

The current version of *OpenSoC Fabric* includes essential functionality to implement a state-of-the-art on-chip network with VCs. Our plans for future work include features that would either help usability or extend functionality. We are certainly open to suggestions from users. However, being a community-driven tool, *OpenSoC Fabric* depends on the contributions of users to grow into a more feature-complete package.

* **Torus topology**: While there are a number of topologies (including fat trees) that we think should be included, our next pick is a torus topology, both folded and unfolded. This class will also implement ring topologies, because they are a special case of a torus. Implementing topologies that are non-traditional for on-chip networks will help *OpenSoC Fabric* to move one level higher in network hierarchy to apply *OpenSoC Fabric* to model internode communication as well as on-chip optical networks. This will help broaden the design-space exploration for future high performance computing.

* **Packetization in hardware**: Packetization of messages and dividing packets into flits is currently performed in the test harness. We plan to provide this functionality in synthesizable hardware that is located at the network boundaries to make the input and output of our network more interoperable with other hardware blocks.

* **Define traffic classes at network endpoints**: Currently injection and ejection queues do not use VCs or any other separation at network boundaries. VCs are only used inside the network for performance improvements and to avoid network deadlocks. However, we intend to divide the injection and ejection queues at every endpoint to one per traffic class (one traffic class may be assigned to multiple VCs) such as to avoid protocol deadlocks.

* **Validation**: We plan to validate *OpenSoc Fabric* against existing validated software models~\cite{Booksim} or independently produced RTL~\cite{Becker_thesis}. We also plan to verify the functionality of the software models Chisel produces against the RTL.

* **Debugging and visualization**: We also would like to create a suite of tools to more easily debug designs, visualize the network, and produce power and area estimations in the software models.

* **Endpoint connectivity**: As previously stated, we are currently planning to implement the AXI4-Lite interface~\cite{Axi}
at the network endpoints. As the list of features and use cases grows, we can extend the list of interfaces to include either custom or more powerful standardized interfaces. In addition, some of these interfaces may include coherency support.

* **More traffic patterns and tracing support**: We plan to define more synthetic traffic patterns in the test hardness, as well as the ability to read traffic from an input file such as to replay communication traces collected through other means.

### License Information

"OpenSoC Fabric, Copyright (c) 2014, The Regents of the University of California, through Lawrence Berkeley National Laboratory (subject to receipt of any required approvals from the U.S. Dept. of Energy).  All rights reserved."

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

(1) Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

(2) Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

(3) Neither the name of the University of California, Lawrence Berkeley National Laboratory, U.S. Dept. of Energy nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

You are under no obligation whatsoever to provide any bug fixes, patches, or upgrades to the features, functionality or performance of the source code ("Enhancements") to anyone; however, if you choose to make your Enhancements available either publicly, or directly to Lawrence Berkeley National Laboratory, without imposing a separate written license agreement for such Enhancements, then you hereby grant the following license: a  non-exclusive, royalty-free perpetual license to install, use, modify, prepare derivative works, incorporate into other computer software, distribute, and sublicense such enhancements or derivative works thereof, in binary and source code form.