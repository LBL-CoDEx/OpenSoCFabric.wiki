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

*OpenSoC Fabric* is an on-chip network generator designed be hierarchical, modular, and high parameterizable. It aims to provide a complete and powerful on-chip network generator with the end goal of using it to design a complete an open-source SoC. *OpenSoC Fabric* consists of a hierarchy of classes, using Scala's object-oriented constructs. Each class (e.g., router) has an abstract definition which includes all the input and output ports as well as functionality common to all child classes. Child classes then define specific attributed and functionality. In addition, the interface between classes is standardized. This way, users wishing to extend or replace modules may easily do so by using principles of object-oriented programming. Each module also takes a list of parameters at the time of instantiation to set numeric values to internal variables. An overview of the hierarchy of classes is shown in figure![hierarchy_diagram](http://socks.lbl.gov/uploads/ffard/OpenSoC/fc03d634c9/hierarchy_diagram.jpg)
