#Summary
PayFabric API wraps payload into JSON object for HTTP request and response. Below lists these objects and their attributes. Please notes that fields will have a suffix "*", if they are required by PayFabric when posted to create a new record.

##[Address](#address)
Address object represents the shipping or billing address. This object may be included as a child attribute of other objects.

| Attribute  | Data Type| Definition
| -----------|:---------| :---------| 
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


####Related Sections
* [Retrieve shipping addresses by customer]()
* [Retrieve a shipping address by id]()

##[CardHolder](#cardholder)
CardHolder object represents the person who owns a card. This object is always included as a child object of Card. Please notes "DriverLicense" and "SSN" will be encrypted and won't expose outside PayFabric.

| Attribute  | Data Type| Definition
| -----------|:---------| :---------| 
| DriverLicense   | String | Driver license  | 
| FirstName*      | String | First name |
| LastName*       | String | Last name|  
| MiddleName      | String | Middle name|  
| SSN             | String | Social security number|  

##[Card](#card)
Card object represents a **CreditCard** , **ECheck ** or **ACH** in customer wallet. 

| Attribute  | Data Type  | Definition
| -----------------|:-------------| :---------| 
| ID              | Guid | Unique identifier for this record  | 
| Tender*          | Options | Tender type. Options are CreditCard, ECheck, or ACH |
| Customer*        | String | Customer name|  
| Account*         | String | CreditCard number, or eCheck/ACH account. Plain text is required for create operation, however it returns masked number when you retrieve it back. |  
| ExpDate*         | String | CreditCard expiration date with format "MMyy". CreditCard Only.|  
| CVC             | String | CVC code. CreditCard Only |  
| StartDate       | Date   | Start date of a credit card. CreditCard Only|  
| CheckNumber*     | String | Check number. eCheck Only.|  
| AccountType*     | String | ACH account type. ACH Only.|  
| Aba*             | String | Bank Routing Number. ACH and eCheck Only|  
| CardName        | String | Visa, MasterCard, and so on. CreditCard Only| 
| IsDefaultCard   | Boolean | Indicate whether this is a default card for a customer. Default is false|  
| IsLocked        | Boolean | Indicate whether this card is locked. Default is false.|  
| IsSaveCard      | Boolean | Indicate whether to store this card into wallet. Valid only if card object is included as child attribute as [Creating a new transaction]()|  
| ModifiedOn      | Date | Modified date of this record|  
| CardHolder*      | Object | Card holder object|  
| Billto          | Object | Address object. The required rule of address object will apply once if it is not NULL.| 
| Identifier      | String | Left to developers to identify this card|  
| UserDefined1    | String | User Defined field 1 |  
| UserDefined2    | String | User Defined field 2 |  
| UserDefined3    | String | User Defined field 3 |  
| UserDefined4    | String | User Defined field 4 |  

##[Transaction Response](#transactionresponse)
3rd party applications submit payment transaction to and get response from PayFabric. The response string is encoded into JSON object.