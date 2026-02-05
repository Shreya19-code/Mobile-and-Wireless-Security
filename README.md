**Case study 1: Disaster-Recovery Wired Ad Hoc Network
A coastal city has been hit by a cyclone, destroying all fixed
backbone communication. Emergency teams deploy a temporary
wired ad hoc network using portable routers, switches, and
laptops interconnected via Ethernet cables.
(a) Explain the characteristics of the communication architecture
used in this scenario and briefly contrast it with a hierarchical
communication architecture.
(b) Design a wired network in Cisco Packet Tracer consisting of
at least 8 end devices such that:
•No single core or central router exists
•The network remains operational even after manual link failures
Configure an appropriate dynamic routing protocol to maintain
connectivity. Simulate at least one link failure and analyze the
routing table changes, and explain how traffic rerouting occurs
after a link failure.
Explain, using routing table snapshots, how the network adapts to
topology changes**

**Case Study 2: Energy-Constrained Wired Data Collection
Network
A forest monitoring system uses wired sensing nodes (simulated
using PCs) powered by lim-ited backup batteries. Each node
periodically sends data to a central server.
Design a wired topology with:
•12 PCs acting as sensing nodes
•1 server acting as data sink
First, simulate the network where all nodes send raw data directly
to the server.
Then, redesign the network by introducing aggregation routers that
reduce redundant trans
-missions.
Compare both designs in terms of: •Number of packet transmissions per node •Logical estimation of energy usage
Analyze how packet transmissions and estimated energy usage
differ between the two designs.**

**Case Study 3: Logical Location Discovery Without GPS
In a wildlife tracking system, GPS cannot be used due to dense
forest cover and cost con
-straints. Nodes must determine their
relative position using network characteristics.
Design a wired network where: •Some nodes act as anchor nodes with known locations •Remaining nodes estimate their position using hop count and
delay measurements
Using tools such as ping and tracert in Packet Tracer: •Demonstrate how a node estimates its logical distance from
anchor nodes •Show how estimation accuracy changes when anchor nodes are
reduced
Explain the sources of error in the estimation process**

**Case Study 4: In
-Network Processing vs Raw Data Forwarding
A smart agriculture system collects soil moisture data using a
wired network. Data can either be forwarded directly to the server
or processed within the network.
Design two wired network configurations:
1. Raw data forwarding from all nodes to the server
2. In
-network aggregation using routers to compute average
values
Ensure both designs have the same number of nodes and traffic
rate.
Compare the two designs based on: •Total packets transmitted •Congestion near the server •End-to-end delay
Analyze how packet transmission count, congestion near the
server, and end
-to
-end delay differ between the two network
configurations**

**Case Study 5: Routing Strategy Under Link Failure
Conditions
A university campus deploys a temporary wired network during a
cultural fest. Due to ex
-posed cabling, link failures are frequent.
Design two wired networks:
1.One using static routing
2.One using dynamic routing
Introduce link failures and observe the behavior of both networks.
Compare the two routing strategies with respect to: •Packet loss •Route convergence time •Control overhead
Support your answer with simulation snapshots and routing table
changes**

