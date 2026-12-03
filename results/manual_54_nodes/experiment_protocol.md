# Manual 54-Node GNS3 Topology Construction Experiment

## Objective
Evaluate manual topology-construction time for a 54-node network and compare it with the automated ArchiMate-to-GNS3 transformation pipeline.

## Reference Topology
- 1 NAT node
- 1 pfSense firewall
- 1 Cisco c3725 router
- 3 Ethernet switches
- 3 Windows 10 client nodes
- 45 TinyCore Linux client nodes
- Total: 54 nodes and 53 physical links
- Each switch connects 16 clients and one router uplink.

## Manual Procedure
Five manual construction runs (0a–0e) were performed by the same researcher using newly created blank GNS3 projects. For each run, the researcher manually added all 54 nodes and established all 53 physical links without copying or duplicating existing project topologies, nodes, or links.

Timing started immediately before creating the new GNS3 project and ended after completion of the final physical link. Device startup, operating-system installation, IP configuration, routing, firewall configuration, and cybersecurity testing were excluded.

## Recorded Durations
- 0a: 875 seconds
- 0b: 832 seconds
- 0c: 795 seconds
- 0d: 801 seconds
- 0e: 782 seconds

Mean: 817.00 seconds; sample standard deviation: 37.26 seconds.

## Automated Comparison
Five automated runs using the corresponding 54-node ArchiMate XML model produced a mean of 350.96 seconds and a sample standard deviation of 1.48 seconds.

Reduction in mean construction time: 57.04%.

## Evidence and Limitations
The five GNS3 project definition files are included in this directory. Their structural properties have been checked for expected node and physical-link counts, device composition, and interface allocation. Saved project files support topology inspection but do not independently verify stopwatch measurements or the manual actions performed.

The comparison uses one researcher and a related network architecture under controlled laboratory conditions; results should not be generalized to arbitrary network sizes or device configurations.
## pfSense Template Difference

The automated and manual 54-node experiments used different GNS3 pfSense templates. The automated workflow used the `pfSense 2.7.2` template with the `pfSense272-Golden.qcow2` disk image and two network adapters. The manual workflow used `pfSense 2.7.2 old`, configured with `empty20G.qcow2`, the `pfSense-CE-2.7.2-RELEASE-amd64.iso` installation image, and six network adapters. Both templates used one virtual CPU, 2048 MB of memory, and e1000 network adapters. Device startup and configuration were excluded from the timing measurements. Nevertheless, the template differences may influence GNS3 node-instantiation overhead and limit strict equivalence between the manual and automated workflows.
