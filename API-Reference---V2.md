# API Reference
This is the official reference documentation for the PayFabric REST API.

Note the following:
* In the request examples of this document, we use the base URI of the PayFabric sandbox server (``https://sandox.payfabric.com``). When you launch your production application you must replace the references to the PayFabric sandbox server base URI with the base URI of the PayFabric production server (``https://www.payfabric.com``).
* A `Card` can mean a credit card or an [eCheck](http://www.echeck.org/overview/what.html).
* Every PayFabric API resource requires [authentication](https://github.com/PayFabric/APIs/tree/v2#authentication).

## Transactions
This section documents API resources related to payment transactions.

### Create a Transaction
Creates a new payment transaction on PayFabric. 

This resource does not submit the transaction to the Payment Gateway. It only creates a record of the transaction on the PayFabric server. You can think of it as an intended transaction which has not yet been executed. Use [Submit a Transaction to Payment Gateway by Transaction Key](#submit-a-transaction-to-payment-gateway-by-transaction-key) to actually submit the transaction to a Payment Gateway.

If you would prefer to create and submit the transaction in a single request see [Create and Submit a Transaction By Transaction Object](#create-and-submit-a-transaction-by-transaction-object).

* Resource: `https://sandbox.payfabric.com/V2/rest/api/transaction/create`
* HTTP Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Object-V2#transaction)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Transaction/Create.cs)

#### Response
```json
{
	"Key":"140527000010"
}
```

#### Related Reading
* [How to Submit Level 2 and 3 Fields](https://github.com/PayFabric/APIs/wiki/Level-2-and-Level-3-Fields)

### Update a Transaction
Updates an existing transaction. 

If the transaction has not been submitted to a payment gateway, then all fields can be updated. If the transaction has already been submitted, only the “UserDefined” fields can be updated.

* Request URI: `https://sandbox.payfabric.com/v2/rest/api/transaction/update`
* HTTP Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Object-V2#transaction)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Transaction/Update.cs)

#### Response
```json
{
    "Result":"true"
}
```

### Submit a Transaction to Payment Gateway by Transaction Key
Submits a transaction to a payment gateway. 

You must create the transaction (see [Create a Transaction](#create-a-transaction)) on the PayFabric server and set all required fields before attempting to submit the transaction to a payment gateway.

* Resource: `https://sandbox.payfabric.com/V2/rest/api/transaction/process/{trx_key}?cvc={CVC}`
* HTTP Method: `GET`
* URL Parameters: `trx_key`,`cvc`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Transaction/Process.cs)

#### Response
Upon success, PayFabric returns a [Transaction Response](https://github.com/PayFabric/APIs/wiki/API-Object-V2#transaction-response) object.
```json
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

### Create and Submit a Transaction by Transaction Object
Creates a transaction and submits the transaction to the payment gateway in a single request.

Use this resource if you want to create and submit a transaction to a payment gateway in a single request. See [Create an Transaction](https://github.com/PayFabric/APIs/wiki/API-Reference---V2#create-a-transaction) and [Submit a Transaction to Payment Gateway by Transaction Key](https://github.com/PayFabric/APIs/wiki/API-Reference---V2#submit-a-transaction-to-payment-gateway-by-transaction-key) if you would rather execute these two steps as separate operations.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/transaction/process?cvc={CVC}`
* HTTP Method: `POST`
* URL Parameters: `CVC`
* Content-Type: `application/json`
* Request Payload: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects-V2#transaction)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Transaction/Process.cs) 

#### Response
Upon success, PayFabric returns a [Transaction Response](https://github.com/PayFabric/APIs/wiki/API-Object-V2#transaction-response) object.
```json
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

### Get a Transaction
Retrieves a transaction from the PayFabric server. To retrieve a transaction you must have the transaction key. The transaction key is generated by the PayFabric server upon successful creation of a new transaction (see [Create a Transaction](#create-a-transaction)).

Credit card and account numbers are returned in a masked format. PayFabric never returns credit card or account numbers in plaintext.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/transaction/{trx_key}`
* HTTP Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Transaction/Retrieve.cs) 
* Response: [Transaction](https://github.com/PayFabric/APIs/wiki/API-Object-V2#transaction)

### Capture a Pre-Authorized Transaction
Pre-Authorized transactions are also known as "BOOK" transactions. This resource enables you to execute BOOK transactions. In a BOOK transaction a merchant captures exactly the same amount as the original amount.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/reference/{trx_key}?trxtype=Ship`
* HTTP Method: `GET`
* URL Parameters: `trx_key`,`trxtype`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Transaction/Capture.cs) 

#### Response
Upon success, PayFabric returns a [Transaction Response](https://github.com/PayFabric/APIs/wiki/API-Object-V2#transaction-response) object.
```json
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
Cancels a transaction.

This resource attempts to cancel a transaction that has already been submitted to a Payment Gateway. PayFabric attempts to cancel a transaction by submitting a VOID transaction to the Payment Gateway. A transaction can only be cancelled if it has not been settled between banks. The settlement time is determined by your Payment Gateway. If a transaction cannot be cancelled, you can [Refund the Customer](#refund-a-customer) instead.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/reference/{trx_key}?trxtype=VOID`
* HTTP Method: `GET`
* URL Parameters: `trx_key`, `trxtype`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Transaction/Cancel.cs) 

#### Response  
Upon success, PayFabric returns a [Transaction Response](https://github.com/PayFabric/APIs/wiki/API-Object-V2#transaction-response) object.
```json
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
Refunds a customer for a previously processed transaction.

To refund a customer, you just submit a CREDIT to the customer that is owed the refund. The amount of the transaction should match the amount that is due to the customer. To perform a CREDIT transaction, you just create a transaction object, set the ``Type`` field to ``Credit``, and then use [Create and Submit a Transaction by Transaction Object](#create-and-submit-a-transaction-by-transaction-object) to execute the transaction.

#### Request
Below is a sample of a CREDIT transaction object. The ``Type`` field should be set to ``Credit``. The ``Card`` field should be set to the credit card that will receive the refund.
```json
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
#### Response
```json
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
## Wallets
This section documents PayFabric’s REST API resources related to wallets. A wallet is a collection of Cards.

### Create a Credit Card
Saves a customer credit card in the PayFabric server.

Saving customer credit cards in the PayFabric server reduces the requirements for passing a PCI compliance audit.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/wallet/create`
* HTTP Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Card](https://github.com/PayFabric/APIs/wiki/API-Object-V2#card)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Wallet/Add.cs) 

#### Request
```json
{
  "Tender": "CreditCard",
  "Customer": "1",
  "Account": "4032030806166550",
  "ExpDate": "0719",
  "CardHolder": {
    "FirstName": "Herb",
    "LastName": "Caen"
  },
  "Billto": {
    "Customer": "Herb Caen",
    "Line1": "600 Ellis Street",
    "City": "San Francisco",
    "State": "CA",
    "Country": "USA",
    "Zip": "94109"
  }
}
```
#### Response
Upon success, PayFabric generates a random ID for this card. This ID is contained in the ``Result`` field of the response.
```json
{
	"Message":"",
	"Result":"1627aea5-8e0a-4371-9022-9b504344e724"   
}
```

### Update an Existing Card
Updates the information of an existing credit card record that you have stored in the PayFabric server. You must create the credit card record before you can use this resource (see [`Create a Credit Card`](https://github.com/PayFabric/APIs/blob/v2/net40/Wallet/Add.cs))
To update a credit card, you create a `Card` object and enter your changes into the object. You then send this object to PayFabric in the body of your HTTP request. PayFabric will read the object and update all of the fields that do not match its existing database record for the card. **When you update a `Card`, omit the `Account` field.** 

PayFabric cannot update the card number of an existing card. To update a card number, delete the old card record and create a new one.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/wallet/update`
* HTTP Method: `POST`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: [Card](https://github.com/PayFabric/APIs/wiki/API-Object-V2#card)
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Wallet/Update.cs) 

#### Response
```json
{
	"Result":"true"
}
```

### Delete a Card
Deletes a credit card from the PayFabric server.

This action is permanent. Credit card information cannot be recovered after it has been deleted.

In the URL of this resource you must provide one parameter, ``id``. This parameter corresponds to the ID of the card. PayFabric generated this random ID when the card was created. Use [Get Cards by Customer](#get-cards-by-customer) to retrieve a list of all of a customer's existing credit cards, including the ID for each card.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/wallet/delete/{id}`
* HTTP Method: `GET`
* URL Parameters: `id`
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Wallet/Remove.cs)

#### Response
```json
{
	"Result":"true"
}
```

### Get Cards By Customer
Retrieve all credit cards for a single customer.

Credit card numbers are returned in masked format.

In the URL of this resource you must provide two paramters, ``customer`` and ``tender``. ``customer`` is the Customer ID. ``tender`` is the type of card you want to retrieve. Setting ``tender`` to ``CreditCard`` returns all credit cards on record for this customer. Setting it to ``ECheck`` returns all eChecks on record.

* Request URI: `https://sandbox.payfabric.com/v2/rest/api/wallet/get/{customer}?tender={TENDER_TYPE}`
* HTTP Method: `GET`
* URL Parameters: `tender`(CreditCard|ECheck)
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/Wallet/Retrieve.cs) 
* Response: An array of [Card](https://github.com/PayFabric/APIs/wiki/API-Object-V2#card)

#### Response
```json
[
  {
    "Aba": "",
    "Account": "XXXXXXXXXXXX9529",
    "AccountType": "",
    "Billto": {
      "City": "San Francisco",
      "Country": "USA",
      "Customer": "",
      "Email": "",
      "ID": "13095a1c-6678-4c5f-a4df-f9def1df33e8",
      "Line1": "600 Ellis Street",
      "Line2": "",
      "Line3": "",
      "ModifiedOn": "1\/1\/0001 12:00:00 AM",
      "Phone": "",
      "State": "CA",
      "Zip": "94109"
    },
    "CVC": null,
    "CardHolder": {
      "DriverLicense": "",
      "FirstName": "Herb",
      "LastName": "Caen",
      "MiddleName": "",
      "SSN": ""
    },
    "CardName": "Discover",
    "CheckNumber": null,
    "Customer": "1",
    "ExpDate": "0716",
    "GPAddressCode": "",
    "GatewayToken": "",
    "ID": "bae561b2-4579-45c1-9845-16de1cce4540",
    "Identifier": "",
    "IsDefaultCard": false,
    "IsLocked": false,
    "IsSaveCard": false,
    "IssueNumber": "",
    "ModifiedOn": "7\/27\/2014 7:45:30 PM",
    "SetupId": null,
    "StartDate": "",
    "Tender": "CreditCard",
    "UserDefine1": "",
    "UserDefine2": "",
    "UserDefine3": "",
    "UserDefine4": ""
  },
  {
    "Aba": "",
    "Account": "XXXXXXXXXXXX6550",
    "AccountType": "",
    "Billto": {
      "City": "San Francisco",
      "Country": "USA",
      "Customer": "",
      "Email": "",
      "ID": "13095a1c-6678-4c5f-a4df-f9def1df33e8",
      "Line1": "600 Ellis Street",
      "Line2": "",
      "Line3": "",
      "ModifiedOn": "1\/1\/0001 12:00:00 AM",
      "Phone": "",
      "State": "CA",
      "Zip": "94109"
    },
    "CVC": null,
    "CardHolder": {
      "DriverLicense": "",
      "FirstName": "Herb",
      "LastName": "Caen",
      "MiddleName": "",
      "SSN": ""
    },
    "CardName": "Visa",
    "CheckNumber": null,
    "Customer": "1",
    "ExpDate": "0719",
    "GPAddressCode": "",
    "GatewayToken": "",
    "ID": "d0bcb0e7-a35a-417e-b868-5dc09e1f590b",
    "Identifier": "",
    "IsDefaultCard": false,
    "IsLocked": false,
    "IsSaveCard": false,
    "IssueNumber": "",
    "ModifiedOn": "7\/27\/2014 5:20:12 PM",
    "SetupId": null,
    "StartDate": "",
    "Tender": "CreditCard",
    "UserDefine1": "",
    "UserDefine2": "",
    "UserDefine3": "",
    "UserDefine4": ""
  }
]
```

## Gateways
This section documents PayFabric’s resources related to Payment Gateways.
### Get All Payment Gateways
This resource returns information for every Payment Gateway currently on record in the PayFabric server.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/setupid`
* HTTP Method: `GET`
* URL Parameters: N/A
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/GatewayAccount/RetrieveAll.cs) 
* Response: An array of [GatewayAccount](https://github.com/PayFabric/APIs/wiki/API-Object-V2#gateway-account-profile)

#### Response
```json
[
  {
    "CardClass": "ECheck",
    "CardClassID": "7",
    "Connector": "PayflowPro",
    "Fields": [
      {
        "Key": "Server.Address",
        "Value": "https:\/\/api.sandbox.paypal.com"
      },
      {
        "Key": "Server.Port",
        "Value": "443"
      },
      {
        "Key": "Server.ProxyAddress",
        "Value": ""
      },
      {
        "Key": "Server.ProxyPort",
        "Value": ""
      },
      {
        "Key": "Server.ProxyUserID",
        "Value": ""
      },
      {
        "Key": "Server.ProxyPassword",
        "Value": ""
      },
      {
        "Key": "Server.TimeOut",
        "Value": ""
      },
      {
        "Key": "Partner",
        "Value": ""
      },
      {
        "Key": "Vendor",
        "Value": ""
      },
      {
        "Key": "UserID",
        "Value": "payments@samsonite.com"
      },
      {
        "Key": "Password",
        "Value": "Samsonite"
      },
      {
        "Key": "MerchantDescriptor",
        "Value": ""
      },
      {
        "Key": "MerchantServiceNumber",
        "Value": ""
      },
      {
        "Key": "CommodityCode",
        "Value": ""
      },
      {
        "Key": "VATNumber",
        "Value": ""
      }
    ],
    "ID": "d468606d-7323-4c9c-9612-7ffb114315f1",
    "Name": "Samsonite",
    "Processor": "PayPal",
    "ProcessorID": "22"
  }
]
```

### Get a Payment Gateway By ID
Retrieves account information for a single Payment Gateway.

Payment Gateway accounts can be configured on the PayFabric web portal. 

Only the fields that uniquely identify a single Payment Gateway account will be returned when using this resource.

In the URL of this resource you must provide one parameter, ``id``. ``id`` the unique identifier for the Payment Gateway that you specified when creating the Payment Gateway account via the PayFabric web portal.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/setupid/{id}`
* HTTP Method: `GET`
* URL Parameters: "id"(Gateway Account Profile GUID)
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/GatewayAccount/Retrieve.cs)
* Response: [GatewayAccount](https://github.com/PayFabric/APIs/wiki/API-Object-V2#gateway-account-profile)

```json
{
  "CardClass": "ECheck",
  "CardClassID": "7",
  "Connector": "PayflowPro",
  "Fields": [
    {
      "Key": "Server.Address",
      "Value": "https:\/\/api.sandbox.paypal.com"
    },
    {
      "Key": "Server.Port",
      "Value": "443"
    },
    {
      "Key": "Server.ProxyAddress",
      "Value": ""
    },
    {
      "Key": "Server.ProxyPort",
      "Value": ""
    },
    {
      "Key": "Server.ProxyUserID",
      "Value": ""
    },
    {
      "Key": "Server.ProxyPassword",
      "Value": ""
    },
    {
      "Key": "Server.TimeOut",
      "Value": ""
    },
    {
      "Key": "Partner",
      "Value": ""
    },
    {
      "Key": "Vendor",
      "Value": ""
    },
    {
      "Key": "UserID",
      "Value": "payments@samsonite.com"
    },
    {
      "Key": "Password",
      "Value": "Samsonite"
    },
    {
      "Key": "MerchantDescriptor",
      "Value": ""
    },
    {
      "Key": "MerchantServiceNumber",
      "Value": ""
    },
    {
      "Key": "CommodityCode",
      "Value": ""
    },
    {
      "Key": "VATNumber",
      "Value": ""
    }
  ],
  "ID": "d468606d-7323-4c9c-9612-7ffb114315f1",
  "Name": "Samsonite",
  "Processor": "PayPal",
  "ProcessorID": "22"
}
```

## Customers
This section documents PayFabric’s resources related to Customers.
### Get Shipping Addresses By Customer
Retrieves all shipping addresses currently on record for a single customer.

In the URL of this resource you must provide one parameter, ``customer``. ``customer`` is the ID of the customer which you specified when creating the customer account via the PayFabric web portal.

* Resource: `https://sandbox.payfabric.com/v2/rest/api/addresses/{customer}`
* HTTP Method: `GET`
* URL Parameters: `customer`(Customer ID)
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/ShippingAddress/RetrieveByCustomer.cs) 
* Response: An array of [Address](https://github.com/PayFabric/APIs/wiki/API-Object-v2#address)

### Get Shipping Address By ID
Retrieves a single shipping address for a single customer. 

In the URL of this resource you must provide one parameter, ``id``. ``id`` is the Customer ID. You created this ID when creating the customer account via the PayFabric web portal.

* Request URI: `https://sandbox.payfabric.com/v2/rest/api/address/{id}`
* HTTP Method: `GET`
* URL Parameters: `id`(Address record GUID on PayFabric)
* Content-Type: `application/json`
* Request Payload: N/A
* Sample Code: [`C#`](https://github.com/PayFabric/APIs/blob/v2/net40/ShippingAddress/Retrieve.cs) 
* Response: [Address](https://github.com/PayFabric/APIs/wiki/API-Object-v2#address)

## Hosted Payment Page
This section documents how to embed PayFabric hosted payment page to your own app.

### Embed PayFabric Hosted Payment Page into your application.
Pre-condition:
> 
1. Check [Create token](https://github.com/PayFabric/APIs/blob/v2/README.md#authentication) to generate a token. Assume token value is @token.
> 
2. Check [Add a Card into Wallet](https://github.com/PayFabric/APIs/wiki/API-Reference---V2#create-a-credit-card) to create a new card. Assume ID is @cardID.
> 
3. Check [Create a New Transaction](https://github.com/PayFabric/APIs/wiki/API-Reference---V2#create-a-transaction) to create a transaction. Assume the transaction key is @trxkey.

* Open create wallet page: Build your URL in this way "https://sandbox.payfabric.com/V2/Web/Wallet/create?Customer=AARONFIT0001&Tender=CreditCard&token=@token" to open hosted create wallet page.(Tender=CreditCard|ECheck)
![Hosted create wallet page](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/HostedCreateWalletPage.png "Hosted create wallet page") 
* Open edit wallet page: Build your URL in this way: "https://sandbox.payfabric.com/V2/Web/Wallet/edit?card=@cardID&token=@token" to open hosted edit wallet page.
![Hosted edit wallet page](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/HostedEditWalletPage.png "Hosted edit wallet page") 
* Open hosted payment page: Then build your URL in this way: "https://sandbox.payfabric.com/V2/Web/Transaction/Process?key=@trxkey&token=@token
![Hosted payment page](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/HostedPaymentPage.png "Hosted payment page") 

### Query string for Hosted Payment Page
Hosted payment page accepts below query string to satisfy some specific situations. You can use below query string by add them to your hosted payment page URL and connect with '&'.
> 
| QueryString| Description | 
| :------------- | ------------- | 
|Country=&Street1=&Street2=&Street3=<br/>&City=&State=&Zip=&Email=&Phone= |This query string can pass billing address to hosted create wallet page and hosted payment page, but for hosted payment page, this query string only works when there is no selected card.|
|USEDEFAULTWALLET|When the value is 0, then the default wallet won't load out while open hosted payment page. And if you set the value as 1 or don't use this parameter, then PayFabric will load the default wallet on hosted payment page by default.|
|tempsave|When the value is 1, then user can only save the transaction on hosted payment page.|
|cardswipe|When the value is true, then PayFabric will start processing the transaction automatically once user swipe the card. But still user can enter card info manually by click Cancel button on the pop up card swipe message box.|
|themename|This parameter is to support 3rd party dynamically pass into theme name via query string. If the value is an existing theme name, then checkout page will use this theme; If the value is an nonexistent theme name, then checkout page will use the device default theme.|
|useshipping|PayFabric will load the shipping address used last time on hosted payment page by default, This parameter is to support 3rd party application choose if they want to load the shipping address automatically. useshipping=0, then PF won't load the shipping address.|