###Setup
* Download the latest version of Kibana
```
#cd /tmp
wget https://github.com/elasticsearch/kibana/archive/master.tar.gz
```
* Extract your archive
```
#tar -xzf master.tar.gz```

* Open config.js in an editor. 
```
#vi kibana-master/src/config.js``` 

* Set the elasticsearch parameter to the **fully qualified hostname** of your Elasticsearch server
```
~~"+window.location.hostname+"~~ 192.168.1.2
```
* Move the contents of the extracted directory to your webserver directory
```
#mv kibana-master kibana3
#mv kibana3 /var/www/```

### MAP

* Kibana by default knows 2 letter country codes, Moloch uses 3.

To _fix _ that we add new map for Kibana ...

* Change to webserver directory for map panel
```
#cd /var/www/kibana3/src/app/panels/map/lib/```

* Download map from moloch source tree
```
#wget https://raw.github.com/aol/moloch/master/viewer/public/jquery-jvectormap-world-en.js```

* Rename file
```
#mv jquery-jvectormap-world-en.js map.world_en.js``` 

* Go back 
```
#cd ..```

* Open editor.html in an editor.
```
# vi editor.html```

* Add world_en to the list 
```
['world',**'world_en',**'europe','usa']
```
###Open your browser

* Point your browser at your shiny new installation
```
http://192.168.1.2/kibana3/```

* You should see big "Oops. Looks like you've upgraded from an old version"

* Click _src/_ link 
```
http://192.168.1.2/kibana3/src/index.html```

* Scroll down and click on "Blank Dashboard"
```
http://192.168.1.2/kibana3/src/index.html#/dashboard/file/blank.json```

* Click on top right  cog icon to open 'dashboard settings'
* Click tab header 'index'
* Select from 'Timestamping' day
* Now you should see 'Index pattern' : _[logstash-]YYYY.MM.DD_
* Change it to **[sessions-]YYMMDD**
* Click tab header 'timepicker'
* You should see Time Field: _@timestamp_
* Replace it to **fpd**
* Click big red 'close' button
* Click 'set a time filter'  and select _1h_
* Click on the right ' add a row'
* Set title to _sessions_, then click 'create row' and 'close'
* Click on the left 'add panel to empty row'
* Select 'select panel type' _histogram_
* Set title to _sessions_
* Set span to _8_
* Set 'time field'  to _fpd_
* Scroll down
* unclick 'auto-interval' and set interval to _1m_
* Click 'add panel' and then 'close'
* You should see new empty histogram with running spinner on top right 
* Wait for spinner to stop
* You should see your first session chart ;)

* Click **+** on right top of chart
* Select 'select panel type' _ map_
* Set 'field' to **g1**
* Select from map list 'world_en'
* Click 'add panel' and 'close'
* Empty world map should appear right to the chart with running spinner
* Wait for spinner to stop
* Hover over the map....


 
# Troubleshoot

* can't get clone working

> try http://www.elasticsearch.org/overview/kibana/installation/

### Map

* can't see **world_en** in map selection list

> did you refresh page - angular does heavy inside browser caching - close all 'kibana tabs' and open new window

* got javascript error 

> did you spell it all same, filename is map.**world_en**.js and in editor.html there is ng-options="f for f in ['world','**world_en**','europe','usa']" and in map.world_en.js is $.fn.vectorMap('addMap', '**world_en**',{"insets": 


***

### Kibana 3 talks directly to Elasticsearch from the browser. This means that your browser communicates directly with Elasticsearch, not via an intermediary. You should configure a reverse proxy to restrict access to Elasticsearch.