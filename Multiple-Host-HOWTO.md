Going from a single host to a multiple host deployment isn't too difficult.

# Moving ElasticSearch

The single node can be moved to a new machine, or left in place.

* Shutdown the node
 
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
* Copy tar file to new machine and untar.  NOTE: Only copy the data directory to one new machine, not all the new machines.
 
 ```
scp /tmp/moloch_all.tgz newmachine:/tmp
 ```

## Give ES enough memory
edit /data/moloch/bin/run_es.sh and change the ES_HEAP_SIZE to about 2/3 the amount of the free memory you have.  This leaves 1/3 for the disk cache

# Open up ElasticSearch 

Modify your central ElasticSearch cluster (single node at this point) config so that it listens to your local network.  Security of your ES cluster is your responsibility!  If you expose ElasticSearch publicly, bad things are easy to accomplish.

* Edit '/data/moloch/etc/elasticsearch.yml'
 * Change network.bind_host from 127.0.0.1 to 0.0.0.0
 * Change discovery.zen.ping.unicast.hosts from localhost to the fqdn
* Shutdown your ElasticSearch cluster (execute on your central ES node).  Restarting ES like this is a one time action only necessary in order to modify its architecture to expose the ES tier for growth and accessibility to other moloch-capture processes across a network.
 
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
NOTE: Today and past days will NOT take advantage of the new nodes. Only FUTURE days (sessions-* indexes) will use the new nodes since by default Moloch uses the number of shardes equal to the number of nodes.

* Edit elasticsarch.yml file
** Change gateway.recover_after_nodes and gateway.expected_nodes to the total number of nodes
** Update discovery.zen.ping.unicast.hosts with up to 4 node names
* Start new nodes
* Verify the new elasticsearch show up in bigdesk, if they don't show up check the logs and firewall issues
* Upgrade DB by running the "db/db.pl upgrade" script



# Capture/Viewer nodes

Assuming you have identical/similar gear, you don't have to build everything from scratch.

* Create a tarball of deps from your current build.
 
 ```
tar cvfz /tmp/moloch_and_nodejs.tgz --exclude /data/moloch/elasticsearch* --exclude 'data/moloch/data' /data/moloch/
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