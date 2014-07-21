# API JSON Objects
PayFabric API wraps payload into JSON object for HTTP request and response. Below lists these objects and their attributes. Please notes that fields will have a suffix "*", if they are required by PayFabric when posted to create a new record.

## Address
Address object represents the shipping or billing address. This object may be included as a child attribute of other objects.

| Attribute  | Data Type| Definition|
| :-----------|:---------| :---------| 
| ID         | Guid | Unique identifier for this record | 
| Customer*   | String | Customer name this address record belong to|
| Country*    | String | Country name|  
| State*      | String | State name|  
| City*       | String | City name |
| Line1*      | String | Street line 1 |
| Line2      | String | Street line 2 |
| Line3      | String | Street line 3 |
| Email      | String | Email address|
| Phone      | String | Phone number |
| ModifiedOn | Date   | Modified date of this record|

##CardHolder
CardHolder object represents the person who owns a card. This object is always included as a child object of Card. Please notes "DriverLicense" and "SSN" will be encrypted and won't expose outside PayFabric.

| Attribute  | Data Type| Definition
| :-----------|:---------| :---------| 
| DriverLicense   | String | Driver license  | 
| FirstName*      | String | First name |
| LastName*       | String | Last name|  
| MiddleName      | String | Middle name|  
| SSN             | String | Social security number|  

##Card
Card object represents a **CreditCard** , **ECheck** in customer wallet. 

| Attribute  | DataType  | Definition
| :-----------------|:-------------| :---------| 
| ID              | Guid | Unique identifier for this record  | 
| Tender*          | Options | Tender type. Options are CreditCard, ECheck |
| Customer*        | String | Customer name|  
| Account*         | String | CreditCard number, or eCheck/ACH account. Plain text is required for create operation, however it returns masked number when you retrieve it back. **When updating a card omit this field. ** |  
| ExpDate*         | String | CreditCard expiration date with format "MMyy". CreditCard Only.|  
| CVC             | String | CVC code. CreditCard Only |  
| StartDate       | Date   | Start date of a credit card. CreditCard Only|  
| CheckNumber*     | String | Check number. eCheck Only.|  
| AccountType*     | String | ACH account type. ACH Only.|  
| Aba*             | String | Bank Routing Number. ACH and eCheck Only|  
| CardName        | String | Visa, MasterCard, and so on. CreditCard Only| 
| IsDefaultCard   | Boolean | Indicate whether this is a default card for a customer. Default is false|  
| IsLocked        | Boolean | Indicate whether this card is locked. Default is false.|  
| IsSaveCard      | Boolean | Indicate whether to store this card into wallet. Valid only if card object is included as child attribute as Creating a new transaction|  
| ModifiedOn      | Date | Modified date of this record|  
| CardHolder*      | [Object](https://github.com/PayFabric/APIs/wiki/API-Objects#cardholder) | Card holder object|  
| Billto          | [Object](https://github.com/PayFabric/APIs/wiki/API-Objects#address) | Address object. The required rule of address object will apply once if it is not NULL.| 
| Identifier      | String | Left to developers to identify this card|  
| UserDefined1    | String | User Defined field 1 |  
| UserDefined2    | String | User Defined field 2 |  
| UserDefined3    | String | User Defined field 3 |  
| UserDefined4    | String | User Defined field 4 |  

##Transaction Response
3rd party applications submit payment transaction to and get response from PayFabric. The response string is encoded into JSON object. Most of the data fields below come from gateway.


| Attribute  | DataType| Definition
| :-----------|:---------| :---------| 
| TrxKey               | String | PayFabric transaction key  | 
| AuthCode             | String | Authorization code comes from gateway |
| Status               | String | Status string comes from gateway. Possible values are "Approved", "Denied", "Declined", "Failure", "More Info"|  
| ResultCode           | String | Result code comes from gateway|  
| Message              | String | Response message comes from gateway|  
| OriginationID        | String | Payment unique identifier comes from gateway|  
| TrxDate              | String | Transaction date|  
| RespTrxTag           | String | A tag value comes from FirstData, which is required to submit along with a ref transaction |  
| CVV2Response         | String | Verification status code of cvc code which comes from gateway|  
| AVSZipResponse       | String | Verification status code of zip code which comes from gateway|  
| AVSAddressResponse   | String | Verification status code of billing address which comes from gateway|  
| IAVSAddressResponse  | String | Bank will ignore address verification if the billing address is an international address. This field comes from gateway to indicate whether it is international|  

##STO
STO stands for Simple Transaction Object. It's a lightweight JSON object including key fields to find a transaction object. The purpose of this object is to reduce the size of data stream. Below is the definition for this object.

| Attribute       | DataType| Definition
| :-----------    |:---------| :---------| 
| Key             | String | PayFabric transaction key  | 
| OriginationID   | String | Payment unique identifier comes from gateway |
| Status          | String | Status string comes from gateway. Possible values are "Approved", "Denied", "Declined", "Failure", "More Info"|  
| TrxDate         | String | Transaction date|  
| Type            | String | Transaction type. The possible values are "Sale","Book","Ship","Void","Credit", and so on.| 

##Document
Document object represents invoice, order, or others entities which a payment paid against with. Many of gateways require merchants to submit transaction fields from a document. In this case, this object will be in use for this reason. It wraps "Header" fields, "Lines" fields, as well as "UserDefined" fields of a document. We have a page explaining the document fields.

| Attribute       | DataType| Definition
| :-----------    |:---------| :---------| 
| Head            | Array | An array of key-value pairs.Usually, the key-value pairs represent the level 2 fields to submit to the gateway.| 
| Lines           | Array | An array of columns object.The columns objects represent the columns that belong to a specific line. Usually the columns objects represent the level 3 fields that you can submit to the gateway.|
| Columns         | Array | An array of key-value pairs. The key-value pairs represent the level 3 fields to submit to the gateway.|
| UserDefined     | String | Up to 50 key value pairs can be stored in this object.| 

### Related Reading
* [Level 2 and Level 3 Fields](https://github.com/PayFabric/APIs/wiki/Level-2-and-Level-3-Fields)

##Transaction
Transaction object is probably the most important part among all objects. It represents a payment transaction that will submit from 3rd party applications and pass through PayFabric.

| Attribute  | DataType| Definition
| :-----------|:---------| :---------| 
| Key             | String | PayFabric transaction key  | 
| Amount*         | Float| Transaction amount |
| Customer*       | String | Customer name|  
| Currency*       | String | Currency code, such as "USD"|  
| Card*  | [Object](https://github.com/PayFabric/APIs/wiki/API-Objects#card) | Card info. If using existing card, just need set the ID fields, otherwise, developer has to submit all fields|  
| SetupId*        | String | Gateway account profile name. This name is configurable on PayFabric Portal.|  
| Tender*         | String | Tender type. Such as "CreditCard", "ECheck"|  
| Type*           | String | Transaction type. The possible values are "Sale","Book","Ship","Void","Credit", and so on. |  
| BatchNumber     | String | Batch number name. You may want to understand more about Batch Processing.|  
| ModifiedOn      | Date| Date time that this transaction was last modified|  
| Shipto   | [Object](https://github.com/PayFabric/APIs/wiki/API-Objects#address)| Shipping address|  
| ReqAuthCode          | String | Required for "Force" transactions |
| ReqOriginid          | String | Required for "Void", "Ship" transactions |
| ReqTrxTag            | String | Required by FirstData for "Void", "Ship" transactions|
| TrxResponse | [Object](https://github.com/PayFabric/APIs/wiki/API-Objects#transaction-response) | Transaction response from gateway|
| Document | [Object](https://github.com/PayFabric/APIs/wiki/API-Objects#document) | Level 2&3 transaction fields, as well as User Defined |
| ReferenceTrxs        | Array  | Array of a [Simple Transaction Object](https://github.com/PayFabric/APIs/wiki/API-Objects#sto) which represents the original transactions. Value is Set if this transaction is a ref transaction.|
| TrxUserDefine1       | String | User Defined field 1 |
| TrxUserDefine2       | String | User Defined field 2 |
| TrxUserDefine3       | String | User Defined field 3 |
| TrxUserDefine4       | String | User Defined field 4 |

> The Require fields above only applies the API of Process a Transaction which will submit transaction fields to gateway, however, if developers are just saving transactions on PayFabric without processing via API Create a Transaction, these field requirements won't apply.

##Gateway Account
Gateway account stands for gateway account profile, which is created on PayFabric portal by merchant. One profile will point one merchant account for a specific tender type. You can go to [Setup Gateway Account](https://github.com/PayFabric/Portal/wiki#setup-gateway-account) for more details.

| Attribute       | DataType| Definition
| :-----------    |:---------| :---------| 
| ID              | GUID   | Unique identifier for this record  | 
| Name            | String | Gateway account profile name |  
| Connector       | String | PayFabric gateway connector name|  
| Processor       | String | Bank processor name| 
| CardClass       | String | "Credit" or "ECheck"  | 
| Fields          | Array  | An array of key value pair for the gateway fields|