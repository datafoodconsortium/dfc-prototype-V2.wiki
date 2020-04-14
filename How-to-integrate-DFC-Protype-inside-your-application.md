On your application, a Provider is having a Catalog of the products he sells.
The DFC prototype will need to read this Catalog from an authenticated API call, in order to import the data.


# 1. Linking Provider accounts between both applications

The Provider needs to create an account on DFC prototype side.
DFC prototype side is using an OIDC implementation to deal with authentication. It is hosted here: https://login.lescommuns.org/auth/realms/master/protocol/openid-connect/auth?client_id=4461746120466f6f6420436f6e736f727469756d&scope=openid&response_type=code&redirect_uri=http%3A%2F%2F185.25.192.252%3A8080%2Flogin%2Fauth%2Fcb&state=Sit1yrILNQx5oOm49n7Lo0GA52DNYwmS-gbeKYLtTsw&session=false
The objective is then to create an acount on this Authorization server and get the Access token that will help to link the Provider between both platforms.
To do so, you need to save the Access Token inside your application and link it to the Provider.

Ideally, this part should be done automatically but you can also use a field and save it manually for the prototype purpose.


# 2. Serving the Catalog

DFC protoype will read the Catalog thanks to an API call. You can reuse an exiting endppint or to create a new one, but the data format has to follow the JSON-LD format (https://json-ld.org/) define into the ontology used by the DFC protoype (https://github.com/datafoodconsortium/ontology).

To avoid complex inceptions at this step, please find a example for the JSON-LD format to use for the Catalog:

`{"@context":{"DFC":"http://datafoodconsortium.org/ontologies/DFC_FullModel.owl#","@base":"https://my-app.com/api/dfc/v1/"},"@id":"/entreprise/13616/catalog","DFC:supplies":[{"DFC:description":"DFC-Oeufs 12 pièces","DFC:quantity":12,"@id":"/suppliedProduct/item21345","DFC:hasUnit":{"@id":"/unit/Piece"}},{"DFC:description":"DFC-Oeufs 6 pièces","DFC:quantity":6,"@id":"/suppliedProduct/item21344","DFC:hasUnit":{"@id":"/unit/Piece"}},{"DFC:description":"DFC-Paniers de légumes 12 Kg.","DFC:quantity":12,"@id":"/suppliedProduct/item21347","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Paniers de légumes 5 Kg.","DFC:quantity":5,"@id":"/suppliedProduct/item21346","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Pesto Fanes de radis 200g 1 pièce","DFC:quantity":1,"@id":"/suppliedProduct/item21340","DFC:hasUnit":{"@id":"/unit/Piece"}},{"DFC:description":"DFC-Pesto Basilic pot 200g 1 pièce","DFC:quantity":1,"@id":"/suppliedProduct/item21339","DFC:hasUnit":{"@id":"/unit/Piece"}},{"DFC:description":"DFC-Pesto fanes de carottes 200g 1 pièce","DFC:quantity":1,"@id":"/suppliedProduct/item21341","DFC:hasUnit":{"@id":"/unit/Piece"}},{"DFC:description":"DFC-potimarron part 250 g.","DFC:quantity":250,"@id":"/suppliedProduct/item21342","DFC:hasUnit":{"@id":"/unit/Gram"}},{"DFC:description":"DFC-Potimarron 2 Kg.","DFC:quantity":2,"@id":"/suppliedProduct/item21343","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Radis ronds 1 Kg.","DFC:quantity":1,"@id":"/suppliedProduct/item21338","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Tomates Ananas 1 Kg.","DFC:quantity":1,"@id":"/suppliedProduct/item21335","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Tomates Mix tomates anciennes pour sauce 5 Kg.","DFC:quantity":5,"@id":"/suppliedProduct/item21337","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Tomates Coeur de boeuf 1 Kg.","DFC:quantity":1,"@id":"/suppliedProduct/item16095","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Tomates Rose de Berne 1 Kg.","DFC:quantity":1,"@id":"/suppliedProduct/item21334","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Tomates Mis tomates anciennes 3 Kg.","DFC:quantity":3,"@id":"/suppliedProduct/item21336","DFC:hasUnit":{"@id":"/unit/Kilogram"}},{"DFC:description":"DFC-Tomates Tomates andines 1 Kg.","DFC:quantity":1,"@id":"/suppliedProduct/item21333","DFC:hasUnit":{"@id":"/unit/Kilogram"}}],"@type":"DFC:Entreprise"}`


# 3. Authenticating the API calls

The DFC Prototype is call your application with the Access Token provided in the step 1. You need to use this token in order to authenticate the request and also to link it with the user inside your application.
The Access Token will be sent through a HTTP Header `Authroization: Bearer hereisthetoken123`.

Actually the Access Token is formated as JSON Web Tokens standard (https://jwt.io/introduction/) and then composed of 3 parts separated by dots: The Header, the Payload and the Signature. These 3 parts are encoded using Base64url method.
It is important to verify the signature to be sure the token is coming form the Authorization server.


# 4. Provide your API details to the DFC team for final integration

Your Application details (name, endpoint, version) needs to be integrated to the DFC Prototype configuration.
Then you can test it on http://185.25.192.252:8080.