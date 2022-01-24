

# Sumary

1. Where in the LDAP tree the data goes
2. objectclass definition for the entity
3. Endpoint names
4. how customers will manage this data.
5. any services that will need to run for this to work… (no more surprises about a database or some other component that needs to run)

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

![image](https://user-images.githubusercontent.com/15937500/150825404-b4b8717f-ea3f-47dd-a383-06d29518c976.png)


## objectclass definition for the entity

Here is the sample`trusted-idp` Entry's structure.

![image](https://user-images.githubusercontent.com/15937500/150825561-71716de0-b9f2-4c03-9279-308b54c60bea.png)


## Endpoint Names
Should be setup according to entity name
`/inbound-saml/trusted-idp/<remoteIdpHost>`, if remoteIdpHost = testHost then : `/inbound-saml/trusted-idp/testHost`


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
