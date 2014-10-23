# OpenSoC Fabric: On-Chip Network Generator

## User and Reference Manual v1.0

### Abstract
This document explains the use and the internal architecture of the *OpenSoC Fabric* on-chip network generator, a parameterizable and powerful on-chip network generator for evaluating future large-scape chip multiprocessors and SoCs. *OpenSoC Fabric* leverages a new hardware DSL, Chisel, which contains powerful abstractions provided by its base language, Scala, and generates both software (C++) and hardware (Verilog) models from a single code base. The *OpenSoC Fabric* infrastructure is modeled after existing state-of-the-art simulators, offers large and powerful collections of configuration options, and is open-source with object-oriented design and functional programming to make functionality extension as easy as possible. This manual does not provide a tutorial on Chisel, which is left to online resources dedicated to this purpose. *OpenSoC Fabric* is released open-source under a GPL license \farzad{check}, to allow anyone to edit the code and contribute back. Being an open-source project, *OpenSoC Fabric* relies on collaborative effort. For more information, please refer to our [website](http://opensocfabric.lbl.gov/).

\farzad{table of contents and figures}

### Authors:

Farzad Fatollahi-Fard, David Donofrio, George Michelogiannakis, John Shalf

Lawrence Berkeley National Laboratory, 1 Cyclotron Road, Berkeley, California 94720

Contact email: \farzad{opensoc email}


### High-Level Overview

*OpenSoC Fabric* is an on-chip network generator designed be hierarchical, modular, and high parameterizable. It aims to provide a complete and powerful on-chip network generator with the end goal of using it to design a complete an open-source SoC. *OpenSoC Fabric* consists of a hierarchy of classes, using Scala's object-oriented constructs. Each class (e.g., router) has an abstract definition which includes all the input and output ports as well as functionality common to all child classes. Child classes then define specific attributed and functionality. In addition, the interface between classes is standardized. This way, users wishing to extend or replace modules may easily do so by using principles of object-oriented programming. Each module also takes a list of parameters at the time of instantiation to set numeric values to internal variables. An overview of the hierarchy of classes is shown in figure 1:

/george{below is figure 1 with caption: Module hierarchy of OpenSoC Fabric. Each module's common attributes and I/O ports are defined in an abstract class. The interface between modules is standardized.}
![hierarchy_diagram](http://socks.lbl.gov/uploads/ffard/OpenSoC/fc03d634c9/hierarchy_diagram.jpg)

*OpenSoC Fabric* implements state-of-the-art wormhole flow control using pipelined routers with and without virtual channels (VCs)~\cite{VC}, and separable allocators with round-robin arbiters. In addition, a mesh and a flattened butterfly~\cite{ffly} topology are provided, each with dimension-order routing (DOR). While we have plans to extend the functionality of this infrastructure, we rely on the contributions of users to make this tool more comprehensive. *OpenSoC Fabric* also includes a test harness (testbench) which generates and injects packets, and also ejects packets from the network. The test harness also defines whether compiling *OpenSoC Fabric* using Chisel will generate C++ or Verilog.

\george{Replace with section numbers}
This manual is organized as follows: Section~\ref{section:using and compiling opensoc fabric} explains how to compile and use this infrastructure, including an overview of the test harness with emphasis on statistics and traffic patterns. Section~\ref{section:parameters} explains each parameter passed from the top-level module below the hierarchy. Section~\ref{section:internal architecture} outlines the functionality, input and output interface, as well as the structure of each module. Finally~\ref{section:interoperability and future plans} provides a brief overview of our immediate plans, especially as they relate standarized interfaces to provide to interoperability with other IP blocks in the context of designing a complete SoC.

### Using and Compiling OpenSoC Fabric

TODO

This section should briefly explain how to compile it, link to chisel tutorials and download URLs, and explain how to change the output from C++ to Verilog and what the other flags in the harness are.

It should also explain how to change the traffic pattern and injection rate, as well as how to collect statistics. Except for parameters (which are in the next section), this section contains everything a user who doesn't want to write code should know.

Then, it explains the test harness a little more for people who want to either define new statistics or more importantly new traffic patterns.

NOTE: You can use the text and figures below to as example statistics and explain how to get those. Explain the steps to generate them, so they can do it too as well as alternative statistics.

![router_utilizations](http://socks.lbl.gov/uploads/ffard/OpenSoC/e17e8ff3ee/router_utilizations.png)

![packet_latencies](http://socks.lbl.gov/uploads/ffard/OpenSoC/455c7476d2/packet_latencies.png)

The two figures below show packet latency and router utilization statistics for a simple 3$\times$1 wormhole network using the functional (C++) model.
Through this process we gained confidence in our ability to quickly generate both functional and RTL models,
an use them for software simulation and hardware emulation with little effort.

