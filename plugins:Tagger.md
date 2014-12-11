plugins:Tagger HOWTO

Tagger plugin allows you to automatically assign tags if certain content matches the item in the tagfile.

Currently tagging by five types of data is possible: IP address, Host(name) md5, email (fields) and uri (fields).
To get started you will need to uncomment tagger.so  plugin in config file.

Then you'd need to prepare and upload your tagger files. Put your IPs into iptagdata, hosts into hosttagdata, md5s into md5tagdata, email fields into emailtagdata and uri fields into uritagdata. Once done, you should be able to upload content with taggerUpload.pl script:
 
./capture/plugins/taggerUpload.pl localhost:9200 ip iptagdata tag tag .. tag
./capture/plugins/taggerUpload.pl localhost:9200 host hosttagdata tag ..
./capture/plugins/taggerUpload.pl localhost:9200 md5 md5tagdata tag
./capture/plugins/taggerUpload.pl localhost:9200 email emailtagdata tag
./capture/plugins/taggerUpload.pl localhost:9200 uri uritagdata tag


The simplest version of tagger file format is just a list of items, one item per line. but advanced format parameters are supported as well. Please see [[TaggerFormat]] for details.
