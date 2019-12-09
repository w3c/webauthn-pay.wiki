Payments use cases intended to inform discussions about Web Authentication capabilities.

A theme common to these use cases is the desire to reduce to a minimum the number of explicit authorization events that interrupt the user's task.

**Note**: In what follows, "merchant" can mean "merchant or their payment service provider." We recognize that for use cases where the payment service provider code is included via an iframe, that the WebAuthn WG is already discussing enabling WebAuthn from an embedded iframe.

# Merchant is relying party

## Merchant authenticates user; shares success flag with issuer

* At enrollment time, merchant shares no authentication information with issuer. Issuer performs its own authentication.
* At transaction time, merchant shares success signal with issuer.

**Note**: This requires a strong trust relationship between merchant FIDO server and issuer.

## Merchant authenticates user; shares subset of FIDO credentials with issuer

* At enrollment time, merchant shares a subset of FIDO credentials with issuer. Issuer performs its own authentication.
* At transaction time, merchant shares a subset of FIDO credentials with issuer for risk assessment or partial revalidation. 

**Note**: FIDO and EMVCo are working to define a subset.

**Note**: Compared to the previous use case, this approach requires some trust relationship between merchant FIDO server and issuer.


## Merchant authenticates user; shares all FIDO credentials with issuer

* At enrollment time, merchant shares registration assertion data with issuer. Issuer performs its own authentication.
* At transaction time, merchant shares authentication assertion data with issuer for full validation.

**Note**: Compared to the previous use case, this approach does not require a trust relationship between merchant FIDO server and issuer.

# Issuing bank is relying party

## Issuing bank provides merchants with access to credentials

* At enrollment time, issuer performs its own authentication and creates FIDO credentials.
* At transaction time, ...

**Note**: This approach enables ...