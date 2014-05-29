#Overview
PayFabric API wraps payload into JSON object for HTTP request and response. Below lists these objects and their attributes. Please notes that fields will have a suffix "*", if they are required by PayFabric when posted to create a new record.

##Address
Address object represents the shipping or billing address. This object may be included as a child attribute of other objects.

| Attribute  | Data Type| Definition
| -----------|:---------| :---------| 
| ID         | Guid | Unique identifier for this record | 
| Customer*   | String | Customer name this address record belong to|
| Country    | String | Country name|  
| State      | String | State name|  
| City       | String | City name |
| Line1      | String | Street line 1 |
| Line2      | String | Street line 2 |
| Line3      | String | Street line 3 |
| Email      | String | Email address|
| Phone      | String | Phone number |
| ModifiedOn | Date   | Modified date |

##CardHolder
CardHolder object represents the person who owns one credit card, eCheck or ACH account. This object is always included as a child object of Card.