Here we describe payments use cases to inform discussions about Web Authentication capabilities.

A theme common to these use cases is the desire to reduce to a minimum the number of explicit authorization events that interrupt the user's task.

**Note**: In what follows, "merchant" can mean the merchant itself, the merchant's payment service provider (e.g., from an iframe), or even a payment handler. We recognize that for use cases where the payment service provider code is included via an iframe, that the WebAuthn WG is already discussing enabling WebAuthn from an embedded iframe.

# Cardholder authentication

* On the merchant site, the cardholder chooses to pay with a card.
* In order to reduce fraud or for other reasons, the merchant chooses to leverage protocols (from EMVCo) intended to authenticate the cardholder. These protocols in turn can take advantage of Web Authentication / FIDO2.

In this protocol, ultimately the issuing bank decides whether it is satisfied with the authentication. However, the issuing bank may delegate some aspects of authentication to the merchant. Below we describe different authentication flows that may take place, and how they may vary according to which party to the transaction is the relying party.

## Issuing bank is relying party

In each flow below:

* The user enrolls an authenticator with the issuing bank. Authenticator enrollment would typically happen outside of a transaction. 
* In these flows, the issuing bank operates a FIDO server and the merchant does not.

### Merchant is not involved in authentication

* At enrollment time, issuer performs its own authentication and creates FIDO credentials.
* At transaction time:
   * The merchant invokes 3DS.
   * If the challenge flow takes place, the issuing bank, via code embedded in the merchant site, redirects the user to an application of the issuing bank.
   * The user authenticates to the issuing bank application (with FIDO credentials).
   * The 3DS protocol completes.

**Notes**:

* At the current time, this is the most common flow.

### Merchant is a pass-through between the issuing bank's FIDO server and the client

* At enrollment time, issuer performs its own authentication and creates FIDO credentials.
* At transaction time:
   * The merchant invokes 3DS. 
   * If the challenge flow takes place, the ACS, via code embedded in the merchant site, requests that the merchant authenticate the user. The ACS provides the parameters necessary for the merchant to perform Web Authentication.
   * The merchant calls Web Authentication (using the issuing bank's parameters) and forwards the authentication assertion data to the issuer, which validates them.
   * The 3DS protocol completes.
  
**Notes**:

* This approach may also reduce friction for guest checkout because the user only enrolls the FIDO authenticator one time with the issuing bank, rather than with each site the user visits.

## Merchant is relying party

In these flows, the merchant bank operates a FIDO server and the issuing bank does not have to. Merchants may prefer this approach in order to exercise more control over the authentication user experience. For more information on this type of use case, see, for example the FIDO white paper "[FIDO & PSD2 – Providing for a Satisfactory Customer Journey](https://fidoalliance.org/white-paper-fido-psd2-providing-for-a-satisfactory-customer-journey/)."

In each flow below:

* The user enrolls the authenticator with the merchant.
* The merchant typically communicates with the issuing bank to validate the identity of the cardholder. For example, this validation might take place via the challenge flow of the 3-D Secure protocol.

### Merchant authenticates user; shares success flag with issuer

* At enrollment time, merchant shares no authentication information with issuer. 
* At transaction time, merchant shares success signal with issuer.

**Note**: This requires a strong trust relationship between merchant FIDO server and issuer.

### Merchant authenticates user; shares subset of FIDO credentials with issuer

* With this approach, the issuing bank operates a FIDO server. The merchant does not.
* At transaction time, merchant shares a subset of FIDO credentials with issuer for risk assessment or partial revalidation. 

**Note**: Compared to the previous use case, this approach requires some trust relationship between merchant FIDO server and issuer.

### Merchant authenticates user; shares all FIDO credentials with issuer

* At enrollment time, merchant shares registration assertion data with issuer.
* At transaction time, merchant shares authentication assertion data with issuer for full validation.

**Note**: Compared to the previous use case, this approach does not require a trust relationship between merchant FIDO server and issuer.

