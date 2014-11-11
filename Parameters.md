# OpenSoC Fabric: On-Chip Network Generator

## User and Reference Manual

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
