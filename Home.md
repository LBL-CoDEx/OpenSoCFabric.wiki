# OpenSoC Fabric: On-Chip Network Generator

## User and Reference Manual

### Abstract
This document explains the use and the internal architecture of the *OpenSoC Fabric* on-chip network generator, a parameterizable and powerful on-chip network generator for evaluating future large-scape chip multiprocessors and SoCs. *OpenSoC Fabric* leverages a new hardware DSL, Chisel, which contains powerful abstractions provided by its base language, Scala, and generates both software (C++) and hardware (Verilog) models from a single code base. The *OpenSoC Fabric* infrastructure is modeled after existing state-of-the-art simulators, offers large and powerful collections of configuration options, and is open-source with object-oriented design and functional programming to make functionality extension as easy as possible. This manual does not provide a tutorial on Chisel, which is left to online resources dedicated to this purpose. *OpenSoC Fabric* is released open-source under a GPL license \farzad{check}, to allow anyone to edit the code and contribute back. Being an open-source project, *OpenSoC Fabric* relies on collaborative effort. For more information, please refer to our [website](http://opensocfabric.lbl.gov/).

