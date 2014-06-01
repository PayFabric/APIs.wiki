# Summary

This page will introduce the level 2/3 credit card processing support by PayFabric

### What is Level 2 Processing
Level 2 credit card processing refers to a more detailed transaction designed to support business-to-business (B2B) payment processing. Business or government clientele require business-specific payment methods, with the ability to monitor and control corporate and employee spending. Level 2 credit card processing simplifies the B2B transaction, improving customer service for your business clientele and providing them with more accurate transaction reports.

### What is Level 3 Processing
Level 3 credit card processing requires the most detailed data, and the transactions are often made with government or corporate purchasing cards. Government agencies and businesses use purchasing cards for enhanced reporting and more control over employee purchases. The data fields required for Level 3 processing includes those from Level 2 transactions, in addition to a number of others such as item product codes, item descriptions and quantities, item tax rate, ship from postal code, freight amount, duty amount, destination postal code, destination country code, and more.

# L2/3 Fields via PayFabric
Developers can submit level 2 and level 3 fields during creating, updating or processing a transaction. More specificly speaking, developers will encode L2/3 fields into the attribute `Document` of object [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#transaction).
```c#
// Sample JSON string for L2/3 fields
{
    "Amount": "3225.00",
    "Tender": "CreditCard",
    "Type": "Sale",
    "Customer": "ARRONFIT0005",
   
    ...

    "Document" : 
	{
		"Head":
		{
			"CompanyName": "Adventure Work Ltd",
			"Comment1":"Urgent",
			"Comment2":"",
			"Comment3":"",
			"Desc":"24x Bike",
			"DiscountAmount":"0",
			"DutyAmount":"0",
			"FreightAmount":"0",
			"InvoiceNumber":"INV14-98870",
			"LocalTaxAmount":"0",
			"NationalTaxAmount":"0",
			"OrderDate":"01/01/2014",
			"PONumber":"PUR14-009872",
			"ShipFromZip":"92806",
			"ShipToCountry":"US",
			"ShipToFirstName":"JIM",
			"ShipToLastName":"MA",
			"TaxAmount":"0",
			"TaxExempt":"1",
			"TaxRate":"0",
			"VATRegistrationNumber":"67998AEED9093",    
			"VATTaxRate":"0",
			"VATTaxAmount":"0",
			"AlternateTaxAmount":"0",
			"AlternateTaxID":"0",
			"CustomerVATRegistarionNumber":"1233IIAEDDAA",
			"MerchantDescriptor": "AW"
		},
		"Lines":
		[
			{
				"ItemAmount": "1200.00",
				"ItemCatalogNumber":"BK",
				"ItemCommodityCode":"24X BIKE",
				"ItemCost":"112.00",
				"ItemCostCenterNumber":"A01987",
				"ItemDesc":"Mountain Bicycle",
				"ItemDiscount":"0",
				"ItemFreightAmount":"0",
				"ItemHandlingAmount":"0",
				"ItemPickupCity":"ANAHEIM",
				"ItemPickupCountry":"US",
				"ItemPickupState":"CA",
				"ItemPickupStreet":"2099 S State College Blvd",
				"ItemPickupZip":"92806",
				"ItemProdCode":"B872",
				"ItemQuantity":"80",
				"ItemTaxAmount":"0",
				"ItemTaxRate": "0",
				"ItemTaxType": "0",
				"ItemTrackingNumber": "B872",
				"ItemUNSPSCCode": "",
				"ItemUOM": "SET",
				"ItemUPC": ""
			},
    		{
				"ItemAmount": "2025.00",
				"ItemCatalogNumber":"BK",
				"ItemCommodityCode":"24X BIKE",
				"ItemCost":"112.00",
				"ItemCostCenterNumber":"A01987",
				"ItemDesc":"Mountain Bicycle",
				"ItemDiscount":"0",
				"ItemFreightAmount":"0",
				"ItemHandlingAmount":"0",
				"ItemPickupCity":"ANAHEIM",
				"ItemPickupCountry":"US",
				"ItemPickupState":"CA",
				"ItemPickupStreet":"2099 S State College Blvd",
				"ItemPickupZip":"92806",
				"ItemProdCode":"B872",
				"ItemQuantity":"80",
				"ItemTaxAmount":"0",
				"ItemTaxRate": "0",
				"ItemTaxType": "0",
				"ItemTrackingNumber": "B872",
				"ItemUNSPSCCode": "",
				"ItemUOM": "SET",
				"ItemUPC": ""
			}
		]
	}
}
```

The L2/3 fields required by each payment gateway are different. One of missions of PayFabris is to unify these fields to maximum simplify the coding effort of developers. The below table lists the common fields which are required by all gateways we support currently. In other word, once you will support level 2 or level 3 fields in your application, you have to encode following fields into `document` attribute.

| All Gateways    | L2/3 | Description       | 
| ----------------|:-----|:------------------| 
| InvoiceNumber   | L2   | Invoice number | 
| PONumber        | L2   | Purchase order number |
| ShipFromZip     | L2   | Shipping address zip code|  
| ShipToFirstName | L2   | Shipping to person |  
| ShipToLastName  | L2   | Shipping to person |
| TaxAmount       | L2   | Tax amount         |
| ItemAmount      | L3   | Item amount        |
| ItemCost        | L3   | Item cost          |
| 

 