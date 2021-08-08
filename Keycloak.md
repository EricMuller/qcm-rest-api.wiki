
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
