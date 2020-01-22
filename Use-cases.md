Here we describe payments use cases to inform discussions about Web Authentication capabilities.

A theme common to these use cases is the desire to reduce to a minimum the number of explicit authorization events that interrupt the user's task.

**Note**: In what follows, "merchant" can mean the merchant itself, the merchant's payment service provider (e.g., from an iframe), or even a payment handler. We recognize that for use cases where the payment service provider code is included via an iframe, that the WebAuthn WG is already discussing enabling WebAuthn from an embedded iframe.

# Cardholder Authentication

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

### Merchant is a pass-through between the issuing bank's FIDO server and the client ("federated authentication")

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

* The user enrolls an authenticator with the merchant.
* The merchant typically communicates with the issuing bank to validate the identity of the cardholder. For example, this validation might take place via the challenge flow of the 3-D Secure protocol.

### Merchant shares authentication information at transaction time

In these flows, the amount of information may vary in part based on the trust relationship between the merchant and the issuing bank. For example:

* **Minimal sharing**: merchant only shares a "success signal" with issuer.
* **Moderate sharing**: merchant shares a subset of FIDO credentials with issuer for risk assessment or partial revalidation. 
* **Maximal sharing**: merchant shares authentication assertion data with issuer for full validation.

# Discussion

Many thanks to comments from Jonathan Grossar and Benjamin Tidor for questions in this section.

## Goals

* Reducing user friction (a key to conversion rates). An ideal experience is two steps: click the "buy" button, then authenticate (e.g., touch authenticator or facial recognition). 
  * Question: Can two gestures be combined into one, where clicking the "buy" button constitutes the presence check required by Web Authentication?
* Reduce need for merchant to embed resources from third-party (e.g., issuing bank) origins in their pages.
  * Question: Can the browser implement some of the functionality performed by embedded ACS code?
* Reduce need for real-time network requests to the issuing bank (due to security and maintenance costs of banks providing network-facing services).
  * Question: Instead, consider a store-and-forward model where messages can be queued if a component is unavailable.
* Support origin-constrained use cases (e.g., one authenticator identity used for banking that can only be used in a first party context and never from a third; and one identity used only from third party contexts and never from a first party (banking) context). 

## Enrollment Journeys

* How does the merchant or issuing bank know whether the cardholder has an authenticator?
* How does the merchant or issuing bank know whether the cardholder has an authenticator already registered with the relying party?