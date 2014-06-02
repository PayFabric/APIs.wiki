# API Reference

* In the following sections, we use the sandbox server address as an example. To go live, you must replace the ``https://sandbox.payfabric.com`` with ``https://www.payfabric.com``.
* `Card` in this article not only refers to Credit Card, but also ECheck.
* [Authentication](https://github.com/PayFabric/APIs#authentication) is required by every method calls.

### Create a new Transaction
To create and save a new payment transaction on PayFabric without submitting to pament gateway. 

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/create`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#transaction)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Transaction/Create.cs)

```c#
// Sample response
{
	"Key":"140527000010"
}
```

#### Related Reading
* [How to Submit Level 2/3 Fields](https://github.com/PayFabric/APIs/wiki/Level-2-and-Level-3-Fields)

### Update a Transaction
Update an existing transaction before it's processed. Once a transaction is processed, only the "UserDefined" fields can be updated. 

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/update`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#transaction)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Transaction/Update.cs) 

```c#
// Sample response
{
	"Result":"true"
}
```

### Process a Transaction by Transaction Key
You must make sure the transaction key you are going to process is previously created and saved on PayFabric, as well as all required fields have been set already.  

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/process/{trx_key}`
* Request Method: `GET`
* URL Parameters: `trx_key`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Transaction/Process.cs) 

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

### Process a Transaction by Transaction Object
Besides processing a payment transaction by several steps, PayFabric also offers an API call that can submit and process transaction within one internet round trip, as below.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/process`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#transaction)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Transaction/Process.cs) 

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

### Retrieve a Transaction
You can retrieve a transaction from the PayFabric server by providing the transaction key.In the retrieved transaction details, you will receive the credit card or account number in a masked format. Even if the Transaction object includes the Card object, PayFabric does not return the credit card or account number in a plain text format.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/transaction/{trx_key}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Transaction/Retrieve.cs) 
* Response: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#transaction)

### Capture a Pre-Authorized Transaction
Pre-Authorized transaction is known as "Book" transaction. This method call is designed for the simple case to capture a pre-authorized transaction, that is, merchant will capture exactly the same amount as the original amount. If this is not your case, [Process a Transaction by Transaction Object] is a suitable solution for you.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/reference/{trx_key}?trxtype=Ship`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Transaction/Capture.cs) 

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
	"TrxKey":"140500229002"
}
```

### Cancel a Transaction
In PayFabric, "Cancel Transaction" is submitting a VOID transaction to gateway. An original transaction is able to be cancelled only if it is not "Settled" between Banks. The settlement time is determined by payment gateway. So that your VOID transaction may be denied due to this reason. In this case, you will look into the section of [Refund a Customer](https://github.com/PayFabric/APIs/wiki#refund-a-customer).

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/reference/{trx_key}?trxtype=VOID`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Transaction/Cancel.cs) 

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
	"TrxKey":"140500229002"
}
```

### Refund a Customer
In PayFabric, Refunding a customer is nothing different to submit a CREDIT transaction onto payment gateway. The API call is identical with [Process a Transaction by Transaction Object](https://github.com/PayFabric/APIs/wiki#process-a-transaction-by-transaction-object). The difference is how to build the transaction object. Below is the sample payload to submit a CREDIT transaction.

```c#
// POST this JSON object to URI
{
  "Customer": "ARRONFIT0003",
  "Amount": "10.05",
  "Currency": "USD",
  "Type": "Credit",
  "SetupId": "PayPal",
  "Card": {
    "Account": "4111111111111111",
    "Tender": "CreditCard",
    "ExpDate": "0123",
    "CardHolder": {
      "FirstName": "Kirthi",
      "LastName": "Bu"
    }
  }
}
```

And below is the sample response for this CREDIT transaction.

```c#
{
    "AVSAddressResponse": null,
    "AVSZipResponse": null,
    "AuthCode": null,
    "CVV2Response": null,
    "IAVSAddressResponse": null,
    "Message": "Approved",
    "OriginationID": "A70E6C184BA5",
    "RespTrxTag": null,
    "ResultCode": "0",
    "Status": "Approved",
    "TrxDate": "5\/31\/2014 3:17:27 PM",
    "TrxKey": "140531067716"
}
```

### Add a Card Into Wallet
To reduce the effort of PCI compliance audit, merchants can store customer credit card into PayFabric by this API call. For more secure way, please read [Integration with Hosted Wallet Page](#).

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/create`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Card](https://github.com/PayFabric/APIs/wiki/API-Objects#card)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Wallet/Add.cs) 

```c#
// Sample response
{
	"Message":"",
        
        // New card unique identifier kept by merchant
	"Result":"1627aea5-8e0a-4371-9022-9b504344e724"   
}
```

### Update an Existing Card
Of course PayFabric also supports merchant update an existing card. However for some reasons, card number is not able to be updated. If you must update card number, you have to delete the existing and create a new one.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/update`
* Request Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Card](https://github.com/PayFabric/APIs/wiki/API-Objects#card)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Wallet/Update.cs) 

```c#
// Sample response
{
	"Result":"true"
}
```

### Remove a Card
Removed card is not recovable.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/delete/{id}`
* Request Method: `GET`
* URL Parameters: `id`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Wallet/Remove.cs)

```c#
// Sample response
{
	"Result":"true"
}
```

### Retrieve Cards By Customer
It's a common scenario that retrieving all cards by customer. PayFabric will return masked card instead of the plain text. In this method call, `customer` is the unique name submitted when adding card.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/wallet/get/{customer}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/Wallet/Retrieve.cs) 
* Response: An array of [Card](https://github.com/PayFabric/APIs/wiki/API-Objects#card)

### Retrieve All Gateway Account Profiles
This method call will return all gateway account profiles by PayFabric account.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/setupid`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/GatewayAccount/RetrieveAll.cs) 
* Response: An array of [GatewayAccount](https://github.com/PayFabric/APIs/wiki/API-Objects#gateway-account)

### Retrieve a Gateway Account Profile By Id
Gateway account profile is mandatory to successfully submit payment to gateway. These profiles are configured on PayFabric portal. Please go back to [Setup Gateway Account] for more information. Only the fields which are identifying a gateway account profile will be returned to developers. `id` is part of URL which is refering to the unique identifier of gateway account profile.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/setupid/{id}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/GatewayAccount/Retrieve.cs)
* Response: [GatewayAccount](https://github.com/PayFabric/APIs/wiki/API-Objects#gateway-account)


### Retrieve Shipping Addresses By Customer
In some cases, developers want to retrieve all shipping addresses of a specific customer. Thi api call will fit this scenario. `customer` is the unique name of customer.

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/addresses/{customer}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/ShippingAddress/RetrieveByCustomer.cs) 
* Response: An array of [Address](https://github.com/PayFabric/APIs/wiki/API-Objects#address)

### Retrieve Shipping Address By Id
Normally, this method call will be called after get all shipping addresses by a customer. So that developers will know the unique identifier and make this consequence call. 

* Request URI: `https://sandbox.payfabric.com/rest/v1/api/address/{id}`
* Request Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/master/net40/ShippingAddress/Retrieve.cs) 
* Response: [Address](https://github.com/PayFabric/APIs/wiki/API-Objects#address)