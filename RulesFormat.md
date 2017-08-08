Rules files are new to 0.19 and are still an experimental feature.  They allow you to specify actions to perform when criteria is met with certain fields.  The files are in yaml format and are specified in the config.ini using `rulesFiles=` setting.  

There can be multiple rules per file.  Each rule must have a
* name - friendly name
* when - when is the rule checked
* fields - what fields to check
* ops - 

    ---
    version: 1
    rules:
    - name: "Drop tls"
      when: "fieldSet"
      fields:
        protocols:
        - tls
       ops:
         _maxPacketsToSave: 10</code>