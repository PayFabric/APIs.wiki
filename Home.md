# API Endpoint

In the following sections, we use the sandbox server address as an example. To go live, you must replace the ``https://sandbox.payfabric.com`` with ``https://www.payfabric.com``.

#### [Create a new Transaction](#createtrx)
To create and save a new payment transaction on PayFabric without submitting to pament gateway. 

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/create`
* Request Method: `POST`
* URL Parameters: None
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#trx)

```c#
// Sample response
{
	"Key":"140527000010"
}
```

#### [Update a Transaction](#updatetrx)
Update an existing transaction before it's processed. Once a transaction is processed, only the "UserDefined" fields can be updated. 

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/update`
* Request Method: `POST`
* URL Parameters: None
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#trx)

```c#
// Sample response
{
	"Result":"true"
}
```

#### [Process a Transaction by transaction key](#proctrx1)
You must make sure the transaction key you are going to process is previously created and saved on PayFabric, as well as all [required fields](#) have been set already.  

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/process`
* Request Method: `GET`
* URL Parameters: `trx_key`
* Content-Type: `application/json`
* Request Payload: None

```c#
// Sample response - a transaction response object
{
	"AVSAddressResponse":"Y",
	"AVSZipResponse":"Y",
	"AuthCode":"010010",
	"CVV2Response":"Y",
	"IAVSAddressResponse":"Y",
	"Message":"APPROVED",
	"OriginationID":"987220999",
	"RespTrxTag":"",
	"ResultCode":"0",
	"Status":"Approved",
	"TrxDate":"",
	"TrxKey":"140500229001"
}
```

#### [Process a Transaction by transaction object](#proctrx2)
Besides processing a payment transaction by several steps, PayFabric also offers an API call that can submit and process transaction within one internet round trip, as below.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/process`
* Request Method: `POST`
* URL Parameters: None
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#trx)

```c#
// Sample response - a transaction response object
{
	"AVSAddressResponse":"Y",
	"AVSZipResponse":"Y",
	"AuthCode":"010010",
	"CVV2Response":"Y",
	"IAVSAddressResponse":"Y",
	"Message":"APPROVED",
	"OriginationID":"987220999",
	"RespTrxTag":"",
	"ResultCode":"0",
	"Status":"Approved",
	"TrxDate":"",
	"TrxKey":"140500229001"
}
```