### High-Level Overview

*OpenSoC Fabric* is an on-chip network generator designed be hierarchical, modular, and high parameterizable. It aims to provide a complete and powerful on-chip network generator with the end goal of using it to design a complete an open-source SoC. *OpenSoC Fabric* consists of a hierarchy of classes, using Scala's object-oriented constructs. Each class (e.g., router) has an abstract definition which includes all the input and output ports as well as functionality common to all child classes. Child classes then define specific attributed and functionality. In addition, the interface between classes is standardized. This way, users wishing to extend or replace modules may easily do so by using principles of object-oriented programming. Each module also takes a list of parameters at the time of instantiation to set numeric values to internal variables. An overview of the hierarchy of classes is shown in figure \ref{figure:hierarchy}. Figure\ref{figure:datapath} is an abstract diagram to show the modules that that flits traverse from the time they enter the network until they exit.

![OpenSoC Fabric Hierarchy][OpenSoC-Hierarchy]

<!---
![Module hierarchy of OpenSoC Fabric. Each module's common attributes and I/O ports are defined in an abstract class. The interface between modules is standardized.\label{figure:hierarchy}](http://socks.lbl.gov/uploads/ffard/OpenSoC/fc03d634c9/hierarchy_diagram.jpg)
-->

![OpenSoC Fabric Block Diagram][OpenSoC-Block]

![Example 2D 4x4 Mesh Topology][4x4Mesh]
![Example 2D 4x4 Flattened Butterfly Topology][4x4FlatBfly]

*OpenSoC Fabric* implements state-of-the-art wormhole flow control using pipelined input-queued routers with and without virtual channels (VCs)~\cite{VC}, and separable allocators with round-robin arbiters. In addition, a mesh and a flattened butterfly~\cite{ffly} topologies are provided that support concentration, shown in figures \ref{figure:mesh} and \ref{figure:ffly}, each with dimension-order routing (DOR). While we have plans to extend the functionality of this infrastructure, we rely on the contributions of users to make this tool more comprehensive. *OpenSoC Fabric* also includes a test harness (testbench) which generates and injects packets, and also ejects packets from the network. The test harness also defines whether compiling *OpenSoC Fabric* using Chisel will generate C++ or Verilog, as shown in figure 1.

![Chisel Development Flow][Chisel]

\george{Replace with section numbers}
This manual is organized as follows: Section~\ref{section:using and compiling opensoc fabric} explains how to compile and use this infrastructure, including an overview of the test harness with emphasis on statistics and traffic patterns. Section~\ref{section:parameters} explains each parameter passed from the top-level module below the hierarchy. Section~\ref{section:internal architecture} outlines the functionality, input and output interface, as well as the structure of each module. Section~\ref{section:interoperability and future plans} provides a brief overview of our immediate plans, especially as they relate standardized interfaces to provide to interoperability with other IP blocks in the context of designing a complete SoC. Finally, section~\ref{section:license} contains the license legal text.


[OpenSoC-Hierarchy]: media/OpenSoC-Hierarchy.png "OpenSoC Fabric Hierarchy"
[OpenSoC-Block]: media/NoC-diagram.png "OpenSoC Fabric Block Diagram"
[4x4Mesh]: media/mesh.png "Example 2D 4x4 Mesh Topology"
[4x4FlatBFly]: media/flfy.png "Example 2D 4x4 Flattened Butterfly Topology"
[Chisel]: media/chisel.png "Chisel Development Flow"
