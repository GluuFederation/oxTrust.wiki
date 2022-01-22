

# Sumary

1. Where in the LDAP tree the data goes
2. objectclass definition for the entity
3. Endpoint names
4. how USG will manage this data.
5. any services that will need to run for this to work… (I don’t want any more surprises about a database or some other component that needs to run)

## Important Note

The entity should have the same name everywhere, as it's the same entity.

I'm using `trusted-idp`, as it's an idp that is trusted by gluu-server to receive third party (aka inbound) saml. 

We still have the the following options:
- `inbound-idp`
- `saml-idp`

## Where in the LDAP tree the data goes

To implement the Inbound Saml Persistence API, we gonna create a new ou in ldap i.e. `o=gluu,ou=trusted-idps` which contains entries for every trusted Remote Idp used by inbound-saml module. 

Each entry will contain the attributes like inum, remoteidpName, remoteIdpHost, selectedSingleSignOnService, supportedSingleSignOnServices, signingCertificate, according to openapi specs here: https://app.swaggerhub.com/apis-docs/chris-hawk/inbound-saml/1.0.0

`remoteIdpHost` should be never duplicated.

![image](https://user-images.githubusercontent.com/15937500/150534083-107be412-6fb7-478b-9462-26c9afd6fdac.png)


## objectclass definition for the entity

Here is the `trusted-idp` Entry's structure.

![image](https://user-images.githubusercontent.com/15937500/150534377-579af379-3da8-4d87-aaaa-77dd800a7b93.png)


## Endpoint Names
Should be setup according to entity name
`/inbound-saml/<entity_name>`, i.e.: `/inbound-saml/trusted-idp/`


## How to manage the data

- Using this api endpoint (as openapi specs), calling an endpoint.
- using the "create from metadata url" feature in inbound-saml module,
POST to `/inbound-saml/trusted-idps/metadata` using `BASIC auth` (for MVP), json containing 
 	- name(any name), 
	- url (metadata url). 

## Any services that will need to run for this to work

- oxAuth
- oxTrust
- InboundSaml
- OpenDJ
