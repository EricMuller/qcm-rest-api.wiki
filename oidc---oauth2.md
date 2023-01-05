
## Google console

https://console.developers.google.com/

## Openid connect

The “Access Type” is also important here.
With this we determine the type of OIDC client.
There are 3 different types:

- Confidential

The confidential access type is for server-side applications that require a client secret when converting an access code into an access token. This type should be used for server-side applications.

- Public

The public access type is for client-side applications that need to perform a browser login. With a client-side application, there is no way to keep a secret safe. Instead, it’s very important to restrict access by configuring the correct redirect URIs for the client.

- Bearer only

The bearer-only access type means that the application only allows bearer token requests.
If enabled, this application cannot participate in browser logins.

Everyone should be able to log in to our frontend.
We therefore choose the “Access Type” public.
Here we now also see why the suffix frontend makes sense at this point.

We don’t have to set anything else in the frontend client.

## doc keycloak

https://www.keycloak.org/docs/latest/securing_apps/#_spring_boot_adapter

## apache conf

https://serverfault.com/questions/975432/protecting-apache-uri-with-keycloak-auth

https://www.janua.fr/using-apache2-mod_auth_openidc-module-with-keycloak-openid-connect/
