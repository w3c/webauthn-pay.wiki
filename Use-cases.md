Payments use cases intended to inform discussions about Web Authentication capabilities.

A theme common to these use cases is the desire to reduce to a minimum the number of explicit authorization events that interrupt the user's task.

Note: In what follows, "merchant" can mean "merchant or their payment service provider." We recognize that for use cases where the payment service provider code is included via an iframe, that the WebAuthn WG is already discussing enabling WebAuthn from an embedded iframe.

# Merchant is relying party

## Merchant authenticates user; shares success flag with issuer

* This would require a strong trust relationship between merchant and issuer.

## Merchant authenticates user; shares subset of FIDO credentials with issuer

* Merchant forwards public key (as identifier) to issuer at enrollment time.
* At transaction time, issuer can use subset of FIDO credentials (including the public key) for risk assessment. Issuer can also use subset for partial revalidation.

This approach requires some level of trust between merchant FIDO server and issuer. 

Note: FIDO and EMVCo are working to define a subset.

## Merchant authenticates user; shares all FIDO credentials with issuer

* Merchant forwards public key to issuer at enrollment time.
* At transaction time, issuer uses FIDO credentials for full validation, including the device signature.

This approach requires less trust between merchant FIDO server and issuer.

# Issuing bank is relying party

## Issuing bank provides merchants with access to credentials