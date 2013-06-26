Going from a single host to a multiple host deployment isn't too difficult.  The biggest issues are around opening up elasticsearch to more then just localhost and getting the elasticsearch configuration right.  These instructions assume you've used the easybutton scripts to create a single machine moloch cluster and installed everything into /data/moloch.

# Moving ElasticSearch

If you still have the single node elasticsearch you can either leave it in place and add more elasticsearch nodes to the cluster OR move it to a new machine first.  If you choose to move it here are some basic instructions for moving, otherwise you can skip this step.  For big elasticsearch clusters it is recommended that you use REAL java.

* Shutdown the cluster
 
 ```
curl -XPOST http://localhost:9200/_shutdown
 ```
* Confirm the node has shutdown
 
 ```
ps aux | grep elastic
 ```
* tar up everything
 
 ```
tar cvzf /tmp/moloch_all.tgz /data/moloch
 ```
* Copy tar file to new machine and untar.  NOTE: Only copy the /data/moloch/data directory to ONE new machine, not all the new machines.
 
 ```
scp /tmp/moloch_all.tgz newmachine:/tmp
 ```

## Give ES enough memory
On the NEW machine(s) edit /data/moloch/bin/run_es.sh and change the ES_HEAP_SIZE to about 2/3 the amount of the free memory you have, up to 30G.  This leaves 1/3 for the disk cache.  In general you don't want to give ES more then 30G so that it can use Compressed OOPs.  Our current recommendations - 32G of memory run 1 22G node, 48G of memory run 1 30G node, 64G of memory run 2 22G nodes, 96G of memory run 2 30G nodes.  Use REAL java for big clusters, and uncomment the UseCompressedOops line in the run_es.sh file.

# Open up ElasticSearch 

The easybutton scripts by default locks down elasticsearch to the local machine.  If there will be multiple machines in the elasticsearch cluster you will need modify your central ElasticSearch cluster (single node at this point) config so that it listens to your local network.  Security of your ES cluster is your responsibility!  If you expose ElasticSearch to the internet at large, bad things are easy to accomplish.

* Edit '/data/moloch/etc/elasticsearch.yml'
 * Change network.bind_host from 127.0.0.1 to 0.0.0.0
 * Change discovery.zen.ping.unicast.hosts from localhost to the fqdn
* Shutdown your ElasticSearch cluster (execute on your central ES node).  
 ```
curl -XPOST http://localhost:9200/_shutdown
 ```
* Start ElasticSearch
 
 ```
/data/moloch/bin/run_es.sh
 ```
* Modify the Moloch capture config file /data/moloch/etc/config.ini so that it communicates with your central elasticsearch tier.
 
 Change
 elasticsearch=localhost:9200
 
 to
 elasticsearch=${YOUR_CENTRAL_ES_LISTENER_IP}:9200
* Confirm the single sniffer node is still operational before bringing up a new sniffer node. 

# Adding Elastic Search Nodes
If you've already followed the opening up instructions you don't have to shutdown and restart the node you already have, although it might save debugging time if you do.  You still should make sure you have the same yml file everywhere.

NOTE: Today and past days will NOT take advantage of the new nodes. Only FUTURE days (sessions-* indexes) will use the new nodes since by default Moloch uses the number of shardes equal to the number of nodes.

* Edit elasticsearch.yml file - ALL ES nodes should have the SAME yml file, unless you are running a separate no data master.
 * Change network.bind_host from 127.0.0.1 to 0.0.0.0
 * Change gateway.recover_after_nodes and gateway.expected_nodes to the TOTAL number of ES nodes
 * Update discovery.zen.ping.unicast.hosts with up to 4 ES node names.
 * Copy the elasticsearch.yml file to all ES nodes
* Read section aboue about [Give ES enough memory](Multiple-Host-HOWTO#give-es-enough-memory) 
* Shutdown current nodes (required if ES was not previously opened up)
 ```
curl -XPOST http://localhost:9200/_shutdown
 ```
* Start all nodes (or just the new ones if you didn't issue the shutdown), ES can be flaky if starting up the entire cluster at once, it is usually best to start a single node (one of the nodes listed in discovery.zen.ping.unicast.hosts) and wait 10 seconds before starting the rest of the nodes.
 ```
/data/moloch/bin/run_es.sh
 ```
* Verify the new elasticsearch node(s) show up in head/bigdesk, if they don't show up check the logs (/data/moloch/logs/Moloch.log by default) and firewall issues.
 ```
http://moloches.fqdn:9200/_plugin/head/
http://moloches.fqdn:9200/_plugin/bigdesk/
 ```
* Even with all the config, ES sometimes goes all split brain.  If you never go GREEN, check head/bigdesk on each of the nodes.  If you see a split brain situation, restart just that node.
 ```
curl -XPOST 'http://bad-moloch-node.fqdn:9200/_cluster/nodes/_local/_shutdown'
 ```

* Upgrade DB by running the "db/db.pl ESHOST:ESPORT upgrade" script.  Make sure the number of ES nodes it sees is correct.  You only need to do this on ONE ES node.



# Capture/Viewer nodes

Assuming you have identical/similar gear, you don't have to build everything from scratch.

* Create a tarball of deps from your current build.
 
 ```
tar cvfz /tmp/moloch_and_nodejs.tgz --exclude /data/moloch/elasticsearch* --exclude '/data/moloch/data' /data/moloch/
 ```

* Copy tarball to machines

 ```
scp /tmp/moloch_and_nodejs.tgz newmachine:/tmp
 ```

* Extract the moloch_and_nodejs.tgz onto your new machine.
 
 ```
tar xvf /tmp/moloch_and_nodejs.tgz
 ```

* Start new nodes
 
 ```
/data/moloch/bin/run_viewer.sh  (either from inittab, your service start script, or screen session loop)
/data/moloch/bin/run_capture.sh
 ```