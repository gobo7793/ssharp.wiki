The testing hadoop case study is inspired by the ZNN.com case study by Cheng [1].
In this case study a real load-balancing will be tested. For this,
[Apache Hadoop](https://hadoop.apache.org/) equipped with an adaptive resource manager [2]
was chosen. The real hadoop cluster is set up on a [Docker](https://www.docker.com) environment
based on the platform [Hadoop Benchmark](https://github.com/Spirals-Team/hadoop-benchmark)
to simulate a multi-node cluster. On this case study a test system representing the
Hadoop YARN framework was created and executed.

This case study is part of the paper [3] and the master thesis [4].

## Description

The testing hadoop plattform is a simplyfied model of the Hadoop YARN framework.
The driver connects the yarn model to a real hadoop system executed by hadoop-benchmark
on a Linux host to test the real system by S#.

![Schematic overview of the testing hadoop model](Images/yarnModelArchitecture_en.png)

The benchmarks to execute will be chosen by the benchmark controller based on a transition
system. The client starts the benchmarks on the real cluster through the connector. After
this, the controller performs the monitoring of the cluster, the executed benchmarks and the
MARP value and saves the values in the yarn model. The MARP value sould be changed by the
adaptive resource manager [2] during executing multiple benchmarks on the real cluster and
detected by the test system. To test the detection and the yarn model a few mutation tests
for the adaptive resource manager were added to the platform hadoop-benchmark. The execution
of the case study will be aborted by the oracle if no more nodes on the cluster are available
based on the fault activation at start of the test cases. Other by the oracle detected
violations of the implemented constraints will be writed to a log file. To test the real
cluster, with multiple simulated clients in the yarn model, multiple benchmarks can be
executed at same time on the cluster.

### Faults

There are two faults implemented in the test model:
- `NodeDeadFault`: The hadoop node is dead (overrides other node faults)
- `NodeConnectionErrorFault`: The network connection of the node is broken

All faults can be activated on start of a test case based on a general probability set
for the test execution and the node usage in the previous executed test case. On activating
a fault by S# the fault will be injected on the real cluster, eg. on the test system will
be decided to activate the `NodeDeadFault`, the docker container of the real node will be
stopped. Faults can only injected on worker nodes, not on the controller node.

### Hazards

The main hazard on Hadoop is, that the cluster can't execute any tasks if on all worker nodes
faults are injected. In this case the cluster can't reconfigure itself and the test execution
will aborted. Other hazards are partially related to the yarn model or the driver, eg. on
submitting benchmarks on the real cluster.

### Challenges

The first main challenge on modeling the YARN framework is to connect the S# model to the
real cluster. For this the driver with its components parser, connector and the ssh
connection itself was created. While the parser is only used to monitor the real cluster,
the connector is important to inject and repair faults and start the benchmarks on the
real cluster executed with hadoop-benchmark.

The second main challenge is to detect mutations on the adaptive resource manager. For
this, multiple mutation tests were added to hadoop-benchmark. A mutant will be killed,
if the MARP value won't be changed during execute a test, especially if the MARP value
will be changed on executing the same test without mutants on the adaptive resource manager.

## References

[1]: Shang-Wen Cheng. „Rainbow: Cost-effective Software Architecture-based Self-
adaptation“. AAI3305807. Diss. Pittsburgh, PA, USA: Carnegie Mellon University,
2008. ISBN: 978-0-549-52525-7.

[2]:  B. Zhang, F. Krikava, R. Rouvoy, and L. Seinturier, “Self-Balancing Job
Parallelism and Throughput in Hadoop,” in Distributed Applications and
Interoperable Systems, ser. LNCS, vol. 9687. Springer, 2016, pp. 129–143.

[3]: B. Eberhardinger, H. Ponsar, G. Siegert, and W. Reif. Case Study: Adaptive Test
Automation for Testing an Adaptive Hadoop Resource Manager. Institute for
Software & Systems Engineering, University of Augsburg, Apr. 2018.

[4]: G. Siegert, "Modellbasierte Testautomatisierung eines verteilten, adaptiven
Load-Balancing-Systems", Master Thesis. University of Augsburg, 2018.
