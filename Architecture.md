
Here are some sample deployments of Moloch for different network architectures.  Most of folks will probably run a hybrid of the following since no one solution fits all.  When planning please take into account that currently a single moloch-capture can only process around 2Gbps with no packet drops.  So to scale multiple capture machines and/or multiple-capture process per machine are needed.  

Legend/Info:
* a box represents a physical machine.  
* it is possible to run multiple capture processes per machine
* it is possible, and with high memory machine, desirable to run multiple Elasticsearch processes per machine
* except for single host, it is recommended/useful that all operator access flows through a single apache/viewer combination that can provide better authentication, logging, and single choke point

Security
* All ES instances should have iptables for port 9200-920N and 9300-930N, where N is the number of ES instances per machine, and only allow the capture and viewer machines to connect
* All viewer hosts, except the apache/viewer box, should have iptables for port 8005 and only allow other viewer machines to connect.  The viewer must listen on OS interface if using multiple machines
* The shared viewer instances can listen on localhost since only apache talks to it

# Single Host

[[SingleHostMoloch.gif]]

# Multiple Hosts Monitoring Multiple Network Segments

[[MultiHostMoloch.gif]]

# Multiple Hosts Monitoring High Traffic Networks

[[HighTrafficMoloch.gif]]

# Multiple Clusters

[[MultiClusterMoloch.gif]]