Payments use cases intended to inform discussions about Web Authentication capabilities.

A theme common to these use cases is the desire to reduce to a minimum the number of explicit authorization events that interrupt the user's task.

# Web Authentication from an iframe in the merchant page

* The merchant includes JavaScript from a payment service provider (PSP) in their checkout page via an iframe.
* The payment service provider wishes to authenticate the user with Web Authentication and use the authentication results as input to the 3-D Secure protocol.

For more information on FIDO authentication results as input to 3-D Secure, see [information from FIDO and EMVCo](https://fidoalliance.org/emvco-and-the-fido-alliance-to-address-fido-authentication-inemv-3-d-secure-use-cases/)

# Web Authentication from an iframe in a Payment Handler

* The user pushes a button on the merchant checkout page which invokes Payment Request API. 
* The user interacts with a Payment Handler that wishes to include code in an iframe to authenticate the user with Web Authentication and use the authentication results as input to the 3-D Secure protocol. 

# Delegation by merchant of authentication results to issuing bank

* A user accesses their account on a merchant site via Web Authentication.
* The user checks out and elects to pay with a credit card.
* The merchant site wishes to use the previous authentication results as input to the 3-D Secure protocol. The bank that issued the credit card uses the authentication results in its risk engines.

# Delegation by issuing bank of authentication results to merchant

* TBD