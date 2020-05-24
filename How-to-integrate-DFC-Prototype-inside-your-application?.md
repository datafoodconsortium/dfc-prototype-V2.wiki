On your application, a Provider is having a Catalog of the products he sells.
The DFC prototype will need to deal with this Catalog from an authenticated API call, in order to manipulate the data related to this Catalog.
So basically, you need to provide an API that will:
- Authorize an external request
- Allow basic REST actions with JSON-LD format


# 1 - On Authorization side

## Create an account on the Authorization server

DFC prototype side is using an OIDC implementation to deal with authentication. It is hosted here: https://login.lescommuns.org/auth/realms/master/protocol/openid-connect/auth?client_id=4461746120466f6f6420436f6e736f727469756d&scope=openid&response_type=code&redirect_uri=http%3A%2F%2F185.25.192.252%3A8080%2Flogin%2Fauth%2Fcb&state=Sit1yrILNQx5oOm49n7Lo0GA52DNYwmS-gbeKYLtTsw&session=false
The objective is then to create an account on this Authorization server and get the Access token that will help to link the Provider between both platforms.


## Authenticating the API calls

The DFC Prototype is call your application with the Access Token provided in the step 1. You need to use this token in order to authenticate the request and also to link it with the user inside your application.
The Access Token will be sent through a HTTP Header `Authorization: Bearer hereisthetoken123`.

Actually the Access Token is formatted as JSON Web Tokens standard (https://jwt.io/introduction/) and then composed of 3 parts separated by dots: The Header, the Payload and the Signature. These 3 parts are encoded using Base64url method.

It is important to verify the signature to be sure the token is coming form the Authorization server.


## Link the users between your application and the DFC application

The Access Token is actually providing an `email` information which is actually the OIDC UID, and you can use it to fetch an user of your application.

You can eventually save this email is a specific database field in your database as the DFC OIDC UID. This could be done through a small interface from your Admin allowing your Producer/Distributor to create his account on DFC Authorization platform and get the UID directly from it.


# 2. On Data side

## Data Format

DFC protoype is based on Web Semantic principle and follows an ontology in order to define and structure his Data Model. You can find more details about it here, https://github.com/datafoodconsortium/ontology. 
The data format has to follow the JSON-LD standard (https://json-ld.org/).


## Catalog Manipulation

### List all entries

You need to provide an endpoint that will display the different elements of your Catalog in the JSON-LD standard. 

The endpoint format has to follow REST format basically.

The data structure can be found inside the ontolgy, but let's show you an example for better oversight:

`{"@context":{"DFC":"http://datafoodconsortium.org/ontologies/DFC_FullModel.owl#","@base":"https://my-app.com/api/dfc/v1/"},"@id":"/entreprise/13616/catalog","DFC:supplies":[{"DFC:description":"DFC-Oeufs 12 pièces","DFC:quantity":12,"@id":"/suppliedProduct/item21345","DFC:hasUnit":{"@id":"/unit/Piece"}},{"DFC:description":"DFC-Oeufs 6 pièces","DFC:quantity":6,"@id":"/suppliedProduct/item21344","DFC:hasUnit":{"@id":"/unit/Piece"}},{"DFC:description":"DFC-Paniers de légumes 12 Kg.","DFC:quantity":12,"@id":"/suppliedProduct/item21347","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Paniers de légumes 5 Kg.","DFC:quantity":5,"@id":"/suppliedProduct/item21346","DFC:hasUnit":{"@id":"/unit/Kilogram"}}],"@type":"DFC:Entreprise"}`

### Add an entry

`Work in progress...`

### Update an entry

`Work in progress...`

### Delete an entry

`Work in progress...`


# 3. On DFC Configuration side

Your Application details (name, endpoints, version) needs to be integrated to the DFC Prototype configuration.
Then you can test it on http://185.25.192.252:8080.