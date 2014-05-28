Nginx (and other web servers) can be used to provide TLS client side certificate authentication for Moloch. 


Change config for nginx:
* parse out _CN_ and _Serial_ 
* add _CN_ as username to access log
* pass _CN_ and _Serial_ to Moloch (==backend)

```

ngnix conf sample ..

```



Change config for Moloch:
 * Create a new section for the moloch proxy
 * set userNameHeader to the lower case version of the header nginx is setting.
 * Set the webBasePath to the path used above, all other sections should NOT have a webBasePath
 * Add a viewHost so externals can't just set the userNameHeader and access moloch with no auth


```

moloch conf sample ..

```


Using the Moloch UI (by going directly to a non proxy moloch) make sure the "Web Auth Header" is checked for the users.
