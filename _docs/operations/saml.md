---
layout: default
title: SAML Authentication
parent: Operations
---

# SAML Authentication
{: .no_toc}
Configure single sign-on (SSO) using SAML against your organization's identity provider.
{: .fs-6 .fw-300 }

1. TOC
{:toc}

## Overview

When SAML login is enabled, users are redirected to your identity provider (IdP) — such as Active Directory Federation Services or Entra ID. The IdP sends back a signed SAML response with the user's attributes and group memberships, which KDRS Search & View uses to assign a role.

## Configuration

Edit this file: `/var/kdrs/sv/.env`

`TIP` For security reasons, local login will be disabled when SAML_LOGIN=true
It's still possible to force LOCAL_LOGIN=true, but it is discouraged.

### Variables

| Variable | Description |
|---|---|
| `SAML_LOGIN` | Set to true |
| `IDP_SSO_SERVICE_URL` | The IdP's SSO endpoint |
| `IDP_CERT` | The IdP's public signing certificate in PEM format |
| `ASSERTION_CONSUMER_SERVICE_URL` | KDRS Search & View URL /saml/consume. Tell your IdP to redirect back to this address |
| `SP_ENTITY_ID` | KDRS Search & View URL |
| `ADMIN_GROUP` | Exact name of the admin group - full access
| `ARCHIVER_GROUP` | Exact name of the archiver group - full access with some exceptions
| `MANAGER_GROUP` | Exact name of the archive manager group - access to all archives where own organization is owner or archive, and gives caseworkers access
| `CASEWORKER_GROUP` | Exact name of the caseworker group - no access, unless specifically assigned in app

All four are required. Group names match regardless of case, and a group sent as a full DN matches on its CN part.

### Example

{% highlight bash %}
SAML_LOGIN=true
IDP_SSO_SERVICE_URL=https://idp.example.no/simplesaml/saml2/idp/SSOService.php
IDP_CERT=-----BEGIN CERTIFICATE-----
MIIDCzCCAfOgAwIBAgIJ...
-----END CERTIFICATE-----
ASSERTION_CONSUMER_SERVICE_URL=https://sv.example.no/saml/consume
SP_ENTITY_ID=https://sv.example.no
ADMIN_GROUP=innsyn-admin
ARCHIVER_GROUP=innsyn-arkivar
MANAGER_GROUP=innsyn-arkivleder
CASEWORKER_GROUP=innsyn-saksbehandler
{% endhighlight %}

You may have to specify port number, depending on the proxy config

### Proxy

If you use a proxy in front of the app (recommended), the address is https:// for encrypted communication.

If you don't have a proxy, use http://  \
This can work for internal systems, but external communication should be encrypted.

Often the proxy takes care of the port number (default: 3000) so it's not needed in the config. 

`TIP` You can also adjust the APP_PORT in .env if needed.

## Required IdP attributes

The IdP must release the following attributes:

| Attribute | Description |
|---|---|
| `mail` | Email address, login is refused if missing or invalid |
| `givenName` | First name, login is refused if missing |
| `sn` | Last name, login is refused if missing |
| `company` | Organization name |
| `mobile` | Phone number |
| `memberOf` | Group memberships — used for role assignment |

## Keycloak synchronization
Optional. Creates and updates users and organizations from Keycloak before they log in. Runs when user pages open, and only when something has changed in Keycloak.

| Variable | Description |
|---|---|
| `KEYCLOAK_SYNC` | Set to true to enable |
| `KEYCLOAK_URL` | Keycloak server URL |
| `KEYCLOAK_REALM` | Keycloak realm |
| `KEYCLOAK_CLIENT_ID` | Client with service account, read access to users, groups, clients, organizations and events |
| `KEYCLOAK_CLIENT_SECRET` | Secret for the client |

| Attribute | Description |
|---|---|
| `keycloakId` | Finds the user even if the email changes |
| `organization` | Organization name, used before `company`. `_` becomes space |

In Keycloak, turn on Save events and Save admin events. Without them, every user page runs a full synchronization.

## Apply Configuration

Restart the application to apply the config

{% highlight bash %}
cd /var/kdrs/sv
sudo docker restart sv-app
{% endhighlight %}

Go to http://server:3000 and you should see your IdP login page


