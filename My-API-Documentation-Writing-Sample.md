This is a technical writing portfolio of Tatiana Richter.


# Sample Stripe API Documentation
## Introduction
-> what is Stripe; what is this API about (REST API?); Use this API for ... finance management of online stores..

## How to Connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access.

## How to Authenticate to the Stripe API
go to ... do ... obtain the API Key.
Types of Authentication supported by Stripe:
- bearer token
- OAuth 1.0
- OAuth 2.0
- ...

Example how it may look like:
sk_test_51OY4aVC90KwNrewxHJOsEFO9EAOfXydno1L1VMMQBp68C5Vp2tdBYLcTkVqmmYCGjWdZhUpXlx6nhAGiIs0l8elS00MFmnN70q

## Requests and Responses of the Stripe API
What requests can you use...
What can you expect as a response...

## Functionality

What you can do with the Stripe API
- check balance on a credit card
- do refunds
- create files
...

### Balance
You can use the balance request to find out the available amount on a credit card.

`GET `operation is possible for this request only.

End-point for this:

`{{baseUrl}}/v1/balance`

Responses will return standard codes.

#### Response Code `200 OK`:

`{ "object": "balance", "available": [ { "amount": 0, "currency": "eur", "source_types": { "card": 0 } } ], "livemode": false, "pending": [ { "amount": 0, "currency": "eur", "source_types": { "card": 0 } } ] }`


#### Parameters
parameter 1 -  use it when .... ; type; optional/mandatory; evtl. prefixed values; example ...

#### Responce code `400 Bad Request`
 Example:

`{`
    `"error": {`
        `"code": "parameter_unknown",`
        `"doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",`
        `"message": "Received unknown parameter: parameter 1",`
        `"param": "parameter 1",`
        `"request_log_url": "https://dashboard.stripe.com/test/logs/req_HvSO3MK2hQd3hO?t=1706178320",`
        `"type": "invalid_request_error"`
    `}`
`}`
