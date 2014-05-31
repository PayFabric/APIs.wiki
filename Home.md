# API Reference

* In the following sections, we use the sandbox server address as an example. To go live, you must replace the ``https://sandbox.payfabric.com`` with ``https://www.payfabric.com``.
* `Card` in this article is not only refering to credit card, but also ECheck.
* [Authentication](#) is required by every method calls.

#### [Create a new Transaction](#createtrx)
To create and save a new payment transaction on PayFabric without submitting to pament gateway. 

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/create`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#trx)
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)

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
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#trx)
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)

```c#
// Sample response
{
	"Result":"true"
}
```

#### [Process a Transaction by transaction key](#proctrx1)
You must make sure the transaction key you are going to process is previously created and saved on PayFabric, as well as all [required fields](#) have been set already.  

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/process/{trx_key}`
* Request Method: `GET`
* URL Parameters: `trx_key`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)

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
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#trx)
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)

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

#### [Retrieve a Transaction](#gettrx)
You can retrieve a transaction from the PayFabric server by providing the transaction key.In the retrieved transaction details, you will receive the credit card or account number in a masked format. Even if the Transaction object includes the Card object, PayFabric does not return the credit card or account number in a plain text format.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/{trx_key}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)
* Response: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#trx)

#### [Add a Card Into Wallet](#addcard)
To reduce the effort of PCI compliance audit, merchants can store customer credit card into PayFabric by this API call. For more secure way, please read [Integration with Hosted Wallet Page](#).

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/create`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Card](https://github.com/PayFabric/APIs/wiki/API-Objects#card)
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)

```c#
// Sample response
{
	"Message":"",
        
        // New card unique identifier kept by merchant
	"Result":"1627aea5-8e0a-4371-9022-9b504344e724"   
}
```

#### [Update an Existing Card](#updatecard)
Of course PayFabric also supports merchant update an existing card. However for some reasons, card number is not able to be updated. If you must update card number, you have to delete the existing and create a new one.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/update`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Card](https://github.com/PayFabric/APIs/wiki/API-Objects#card)
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)

```c#
// Sample response
{
	"Result":"true"
}
```

#### [Remove a Card](#deletecard)
Removed card is not recovable.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/delete/{id}`
* Request Method: `GET`
* URL Parameters: `id`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)

```c#
// Sample response
{
	"Result":"true"
}
```

#### [Retrieve Cards By Customer](#allcards)
It's a common scenario that retrieving all cards by customer. PayFabric will return masked card instead of the plain text. In this method call, `customer` is the unique name submitted when adding card.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/get/{customer}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)
* Response: An array of [Card](https://github.com/PayFabric/APIs/wiki/API-Objects#card)

#### [Retrieve All Gateway Account Profiles](#allgateways)
This method call will return all gateway account profiles by PayFabric account.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/setupid`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)
* Response: An array of [GatewayAccount](https://github.com/PayFabric/APIs/wiki/API-Objects#card)

#### [Retrieve a Gateway Account Profile By Id](#gateway)
Gateway account profile is mandatory to successfully submit payment to gateway. These profiles are configured on PayFabric portal. Please go back to [Setup Gateway Account] for more information. Only the fields which are identifying a gateway account profile will be returned to developers. `id` is part of URL which is refering to the unique identifier of gateway account profile.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/setupid/{id}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)
* Response: [GatewayAccount](https://github.com/PayFabric/APIs/wiki/API-Objects#card)


#### [Retrieve Shipping Addresses By Customer](#allshiptos)
In some cases, developers want to retrieve all shipping addresses of a specific customer. Thi api call will fit this scenario. `customer` is the unique name of customer.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/addresses/{customer}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)
* Response: An array of [Address](https://github.com/PayFabric/APIs/wiki/API-Objects#card)

#### [Retrieve Shipping Address By Id](#shipto)
Normally, this method call will be called after get all shipping addresses by a customer. So that developers will know the unique identifier and make this consequence call. 

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/address/{id}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](#) [`PHP`](#) [`Java`](#) [`Python`](#) [`jQuery`](#)
* Response: [Address](https://github.com/PayFabric/APIs/wiki/API-Objects#card)