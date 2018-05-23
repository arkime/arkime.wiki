In most large deployments you start having to deal with multiple users, SSO, Identity Providers, so you'll have to front-end the viewer deployment with a web server that acts as an authentication proxy. There are some instructions on the site on how to get started with the proxying: [https://github.com/aol/moloch/wiki/FAQ#how-do-i-proxy-moloch-using-apache](https://github.com/aol/moloch/wiki/FAQ#how-do-i-proxy-moloch-using-apache). Follow them to get started - I'll go grab a coffee.

Once you have apache installed, you'll need a module that does your favourite brand of federated authentication (openIDConnect, SAML). I used (https://github.com/zmartzone/mod_auth_openidc) in the past, so I will use this for the purposes of this doc - not an implicit recommendation of the module. Lessons should apply the same to the other ones (like the Shibboleth IDP).

1. install mod_auth_openidc (https://github.com/zmartzone/mod_auth_openidc/releases) on your central Viewer host (the already proxied one).
2. you should already have the moloch configuration from the proxy FAQ. Note here - i just proxy it cleartext from the apache process to the moloch process (there are some security and some troubleshooting implications with that): 
```
<VirtualHost molochproxy.awesome.com:443>
SSLEngine On
SSLCertificateFile /etc/moloch/moloch.cer
SSLCertificateKeyFile /etc/moloch/moloch.key
ProxyPass /  http://127.0.0.1:8005/ retry=0
ProxyPassReverse / http://localhost:8005/
</VirtualHost>
```
3. Let's add the authentication portions (adapting the google auth from the mod_auth_openidc README):
```
<VirtualHost *molochproxy.awesome.com*:443>
SSLEngine On
SSLCertificateFile /etc/moloch/moloch.cer
SSLCertificateKeyFile /etc/moloch/moloch.key
ProxyPass /  http://127.0.0.1:8005/ retry=0
ProxyPassReverse / http://localhost:8005/

OIDCProviderMetadataURL https://accounts.google.com/.well-known/openid-configuration
OIDCClientID <your-client-id-administered-through-the-google-api-console>
OIDCClientSecret <your-client-secret-administered-through-the-google-api-console>
OIDCRedirectURI https://*molochproxy.awesome.com*/example/redirect_uri
OIDCCryptoPassphrase <password>

<Location />
   AuthType openid-connect
   Require valid-user
</Location>
RequestHeader set MOLOCH_USER %{OIDC_CLAIM_sub}e
</VirtualHost>
```

Done. This plugin should work with openIDC with a wide range of providers including Microsoft AzureAD, Ping Federate, Google, Github, et cetera. For SAML, pick a different plugin, but configuration should be similar.

Notes:
* the _sub, or any other username claim in federated authentication will more than likely be email-like: username@identity.provider.fqdn, or even email@address@identity.provider.fqdn. Before 1.2, this used to be an issue in the moloch admin page. Hopefully it's not anymore, but if it is you will need to rewrite it.
* you still need to set up the users in moloch - make sure you enable the Web Auth header option
* it is federated auth - everybody can log in unless you change the `Require valid-user` option to a specific claim. Also, per previous point, you can manually control users in moloch.
* I am editing the request header to copy OIDC_CLAIM_sub property to MOLOCH_USER. You can just change the .ini file for viewer to look for the original plugin header (OIDC_CLAIM_sub)
* get with your identity peoples regarding creating the client id, secret, your particular metadata url - they will have to add moloch as an app in whichever platform you use.
* troubleshooting this will involve some `tcpdump -nnA -i lo port 8005` to see what traffic passes betwixt apache and viewer. Your apache logs should also have your username in them in case you're running into the issues with the way too many @ signs, or you need to see what username to add to moloch.