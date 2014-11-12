### Using and Compiling OpenSoC Fabric

TODO

*OpenSoC Fabric* can be downloaded from our [Github] (https://github.com/LBL-CoDEx/OpenSoCFabric) page.  In addition to our scala code, you will first want to install [Chisel.](https://chisel.eecs.berkeley.edu/)  Once Chisel is installed you can navigate to the *hardware/* folder in the OpenSoC git repo.  By default, OpenSoC is configured to a 2x2 Mesh Network with wormhole routing and a concentration of one.  To run a simple random flit injection test with a 100% injection rate simply execute the following command in the *hardware/* folder:
```bash
$ sbt "run --harnessName OpenSoC_CMeshTester_Random --moduleName OpenSoC_CMesh_Flit"
```

By default, OpenSoC will build the C++ model of the network for simulation on your local machine.  Depending on the speed of your machine this test should complete in about a minute.  Once complete, you will find a .vcd file in the *hardware/* folder that is viewable with any vcd viewer (such as [Scansion](http://www.logicpoet.com/scansion/) or [GTKwave.](http://gtkwave.sourceforge.net/))
If you would prefer a Verilog model, rather than the C++ model, then adding the ```--buildVerilog``` command line option will build a verilog model of your network rather than the C++ model.

Currently we have the following tests available:
* **Random Flit with variable injection rate:** This test will inject flits with a random destination at a controlled injection rate set by the command line argument ```--injRate <Rate>``` where *Rate* is an integer representing the desired injection rate percentage.  An example of this test with a 50% injection rate is:

```bash
$ sbt "run --harnessName OpenSoC_CMeshTester_Random_VarInjRate --moduleName OpenSoC_CMesh_Flit --injRate 50"
```

* **Neighbor Pattern with variable injection rate:** This test will inject flits with a neighboring router as a destination at a controlled injection rate set by the command line argument ```--injRate <Rate>``` where *Rate* is an integer representing the desired injection rate percentage.  An example of this test with a 50% injection rate is:

```bash
$ sbt "run --harnessName OpenSoC_CMeshTester_Neighbor_VarInjRate --moduleName OpenSoC_CMesh_Flit --injRate 50"
```

* **Random Packet with 100% injection rate:** This test demonstrates OpenSoC's use of packets vs. flits and will inject packets into the network with a random destination.  This test will drive all network ports to saturation. The command line below will run this test:

```bash
$ sbt "run --harnessName OpenSoC_CMeshTester_Random --moduleName OpenSoC_CMesh"
```

* **Statistics collected from tests:** All of the above tests will generate three .csv files in the *hardware/* folder: *channelUtilOut.csv*, *latency.csv*, and *routerUtilOut.csv*.  These values can be plotted using the included statPlot.py; you will need to have [numPy](http://www.numpy.org/) installed.  Example output plots of flit latencies and router utilization are shown below. Latencies are collected within the tester while router utilization is collected through the use of a probe ```hardware/src/main/scala/busprobe.scala``` which monitors channel and router utilization.

|   Example Router Utilization                   |   Example Packet Latencies                    |
|:----------------------------------------------:|:---------------------------------------------:|
|   ![Example Router Utilization][Router_Util]   |   ![Example Packet Latencies][Packet_Laten]   |


If you would like to add additional tests, or your own modules, you can specify these on the command line by adding your test and/or module to *hardware/src/main/scala/main.scala.*  You will find two switch statements which create a modules and test harnesses.  You will need to edit these statements to include your module or test harness.  The text string in each *case* statement much match exactly the harnessName or moduleName argument passed in on the command line.




Caption for figures: Packet latency and router utilization statistics for a 3x1 wormhole network using the functional (C++) model.





The two figures above show packet latency and router utilization statistics for a simple 3$\times$1 wormhole network using the functional (C++) model.
Through this process we gained confidence in our ability to quickly generate both functional and RTL models,
an use them for software simulation and hardware emulation with little effort.

For the instantiation figure it would be good to place the relevant part of the code that instantiates the network in the tester. This is to show where its all done and how parameters are passed down.

```scala
class MyOpenSoCFabric(parms: Parameters) extends OpenSoCFabric(parms) {
	val numPorts = parms.get[Int]("numPorts")
	val io = new Bundle {
		val Ports = Vec.fill(numPorts) ( new AXI4(parms) )
	}
	
	val myInterfaces = Vec.fill(numPorts){ Module ( new NetworkInterface(parms) ) }
	val myInjectionQs = Vec.fill(numPorts) { Module ( new InjectionQ(parms) ) }
	val myTopo = Module( new Topology(parms) )
	val myEjectionQs = Vec.fill(numPorts) { Module ( new EjectionQ(parms) ) }
	for (i <- 0 until numPorts) {
		io.Ports(i) <> myInterfaces(i).io.AXIPort
		myInterfaces(i).io.OutChannels <> myInjectionQs(i).io.In
		myInjectionQs(i).io.Out <> myTopo.io.InChannels(i)
		myTopo.io.OutChannels(i) <> myEjectionQs(i).io.In
		myEjectionQs(i).io.Out <> myInterfaces(i).io.InChannels
	}
}
```

[Router_Util]: media/router_utilizations.png "Example Router Utilization"
[Packet_Laten]: media/packet_latencies.png "Example Packet Latencies"
