# Oxtrust Api

The oxtrust api is design to provide an easy, intuitive way to consume gluu server feature. Hence it is intented to cover all current oxTrust Admin Ui feature.
# Prerequisis 

1. A running gluu server(mainly 3.1.3 at the time of writing)
1. A tool to make Api calls(postman or you favorite tool)

# Steps require
## Preparation
1. Clone the **oxTrust** project [here](https://github.com/GluuFederation/oxTrust.git).
  `#git clone https://github.com/GluuFederation/oxTrust.git`
1. Change into **oxTrust** directory
1. From master branch fetch the **oxtrust_api** branch
  `#git fetch origin oxtrust_api:oxtrust_api`
1. Swith to that branch
   `#git checkout -b oxtrust_api`
1. Build the war
   `mvn clean package -Dmaven.test.skip=true`
1. Copy the generated war inside gluu container
1. Replace the existing identity.war file with the generated one
1. Restart identity service

## Testing

1. Launch you favorite tool to make api calls
1. Make a get request the this endpoint **https://yourGluuHostname/identity/restv1/api/people** and you will get a list of users.


You can made more request on you want. The documentation for all available endpoint is not ready. Will be soon. 
   


