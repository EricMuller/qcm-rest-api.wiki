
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
sudo chown -R nexus:nexus keycloak-10.0.2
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