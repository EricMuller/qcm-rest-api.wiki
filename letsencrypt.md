
# letsencrypt with apache 2.4 with w10
 
## install windows 10
 download client [win-acme](https://www.win-acme.com/)

>>wacs.exe --source manual --host webmarks.net,nexus.webmarks.net,keycloak.webmarks.net,qcm.webmarks.net --validation filesystem --webroot "C:\apps\Apache24\htdocs" --store pemfiles --pemfilespath C:\apps\apache-certs

>> --force  

Dont crypt PEM for windows

Need a accessible .well-know directory in the root 

## apache 2.4 configuration

- in file httpd.conf

Activate module

LoadModule ssl_module modules/mod_ssl.so
LoadModule xml2enc_module modules/mod_xml2enc.so

LoadModule proxy_html_module modules/mod_proxy_html.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule proxy_http2_module modules/mod_proxy_http2.so
LoadModule rewrite_module modules/mod_rewrite.so


Activate Virtual hosts

Include conf/extra/httpd-vhosts.conf
<IfModule ssl_module>
Include conf/extra/httpd-ssl.conf


- in file httpd-ssl.conf

Comment (dont work in w10)

#SSLPassPhraseDialog  builtin

comment virtualhost

- in file httpd-vhosts.conf


```
<VirtualHost *:80>
	DocumentRoot "${SRVROOT}/htdocs"
	ServerName webmarks.net  
	Serversignature off
	Alias /.well-known "${SRVROOT}/htdocs/.well-known"
    <Directory "${SRVROOT}/htdocs/.well-known">
      Options FollowSymLinks Indexes
      AllowOverride all
      Require all granted
    </Directory>
	RewriteEngine On
	RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```
```
<VirtualHost *:443>
	DocumentRoot "${SRVROOT}/htdocs"
	ServerName webmarks.net
	Alias /.well-known "${SRVROOT}/htdocs/.well-known"
      <Directory "${SRVROOT}/htdocs/.well-known">
        Options FollowSymLinks Indexes
        AllowOverride all
       Require all granted
     </Directory>
     ProxyPass /nexus http://localhost:8081/nexus
     ProxyPassReverse /nexus http://localhost:8081/nexus
    SSLEngine on
    SSLCertificateFile "${CERTROOT}/webmarks.net-chain.pem"
    SSLCertificateKeyFile "${CERTROOT}/webmarks.net-key.pem"
</VirtualHost>
```

