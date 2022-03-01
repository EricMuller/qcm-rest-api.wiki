
[Download](https://www.keycloak.org/archive/downloads-10.0.2.html)

Postgres
----------------

create user keycloak

create database keycloak


Unzip 
-----

``` sh
cd /opt
sudo tar -xzvf keycloak-10.0.2.tar.gz
sudo chown -R keycloak:keycloak keycloak-10.0.2
```

Update Standalone config
---------------

``` sh
sudo vi /opt/keycloak-10.0.2/standalone/configuration/standalone.xml
``` 

1.  Section dataSources

``` xml
<datasources>
  <datasource jndi-name="java:jboss/datasources/KeycloakDS" pool-name="KeycloakDS" enabled="true" use-java-context="true">
    <connection-url>jdbc:postgresql://localhost:5432/keycloak</connection-url>
    <driver>postgresql</driver>
    <pool>
        <max-pool-size>20</max-pool-size>
    </pool>
    <security>
        <user-name>keycloak</user-name>
        <password>keycloak</password>
    </security>
  </datasource>
  ...
<datasources>
``` 

2.  Section drivers

``` xml
<drivers>
  <driver name="postgresql" module="org.postgresql">
     <xa-datasource-class>org.postgresql.xa.PGXADataSource</xa-datasource-class>
  </driver>
  ...
<drivers>
``` 

3.  Datasource Jpa 

``` xml
<spi name="connectionsJpa">
       <provider name="default" enabled="true">
           <properties>
              <property name="dataSource" value="java:jboss/datasources/KeycloakDS"/>
              <property name="initializeEmpty" value="true"/>
              <property name="migrationStrategy" value="update"/>
              <property name="migrationExport" value="${jboss.home.dir}/keycloak-database-update.sql"/>
            </properties>
        </provider>
</spi>
``` 
4. Jdbc

Create folder /opt/keycloak-3.3.0.Final/modules/system/layers/keycloak/org/postgresql/main

Create new file module.xml

``` xml
<?xml version="1.0" ?>
<module xmlns="urn:jboss:module:1.3" name="org.postgresql">
 
    <resources>
        <resource-root path="postgresql-9.2-1004.jdbc41.jar" />
    </resources>
 
    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>
```

Add postgresql-9.2-1004.jdbc41.jar

[download](https://jdbc.postgresql.org/download.html)


5. reverse proxy

in standalone.xml add attribute proxy-address-forwarding="true"

``` xml
<server name="default-server">
                <http-listener name="default" socket-binding="http" redirect-socket="proxy-https" enable-http2="true" proxy-address-forwarding="true" />

```

fix the default frontendUrl whith https uri in order to fix console browser issue ( was loaded over https , but requested an insecured script)

``` xml
 <spi name="hostname">
                <default-provider>default</default-provider>
                <provider name="default" enabled="true">
                    <properties>
                        <property name="frontendUrl" value="${keycloak.frontendUrl:https://keycloak.webmarks.net/auth}"/>
                        <property name="forceBackendUrlToFrontendUrl" value="false"/>
                    </properties>
                </provider>
            </spi>

```

http with apache 2.4  (w10)
---------------
- httpd.conf

LoadModule headers_module modules/mod_headers.so

- httpd-vhost.conf
```
<VirtualHost *:443>
	
	ServerName keycloak.webmarks.net
	
	DocumentRoot "C:\apps\www\keycloak\static"

	<Directory "C:\apps\www\keycloak\static" >
           Options FollowSymLinks Indexes
           AllowOverride all
           Require all granted
    </Directory>
	
    Alias /.well-known "${SRVROOT}/htdocs/.well-known"
		
    <Directory "${SRVROOT}/htdocs/.well-known">
      Options FollowSymLinks Indexes
      AllowOverride all
      Require all granted
    </Directory>


    ProxyRequests Off
    ProxyPreserveHost On
    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Port "443"
	

    ProxyPass / http://keycloak.webmarks.net:8080/
    ProxyPassReverse / http://keycloak.webmarks.net:8080/
	
	
	ErrorLog C:\var\log\httpd\keycloak\error.log
    CustomLog C:\var\log\httpd\keycloak\access.log common
	
	SSLEngine on
    SSLCertificateFile "${CERTROOT}/webmarks.net-chain.pem"
    SSLCertificateKeyFile "${CERTROOT}/webmarks.net-key.pem"
	
	
    #RewriteCond %{HTTP_HOST} !^webmarks.net$ [NC]
    #RewriteRule ^/?(.*)$ https://webmarks.net/$1 [NE,L,R=301]
	
</VirtualHost>
```


keycloak as w10 service
---------------

https://stackoverflow.com/questions/57051516/how-can-i-install-keycloak-as-a-service-so-it-starts-automatically


To install Keycloak 10 as a Windows service, I followed these steps (change paths as needed!):

Add these lines in C:\tools\keycloak-10.0.2\bin\standalone.bat

set JAVA_HOME=C:\tools\openjdk-15_windows-x64\jdk-15
set JBOSS_HOME=C:\tools\keycloak-10.0.2

(I don't like this so much, but I don't want this setting at system or account level)

Open a cmd as Administrator ([WINDOWS]+R, cmd, [CTRL][SHIFT][ENTER])

cd C:\tools\keycloak-10.0.2

md bin\service

xcopy /s docs\contrib\scripts\service\ bin\service

cd bin\service

service.bat install /name keycloak /display Keycloak /startup

net start keycloak

To uninstall, you can do

service.bat /uninstall /name keycloak

P.S. Run across "WFLYSRV0239: Aborting with exit code 1" https://access.redhat.com/solutions/3712111

Solution: make sure JBOSS_HOME is accessible and read-write for the windows user running the service.

### workaround with script import deprecated in new keycloakversion
>standalone.bat -Dkeycloak.profile.feature.upload_scripts=enabled