# Level 2 and 3 Fields
Business, corporate, and purchasing cards are used just like personal credit and debit cards. However, these cards carry higher interchange rates because they offer employers high value (and costly) features such as enhanced reporting and statements. Many merchants can qualify for lower commercial rates  by collecting the more in‑depth Level 2 and Level 3 data with each commercial card transaction.

## Example
When submitting a [Transaction](https://github.com/PayFabric/APIs/wiki/API-Objects#transaction) developers can incorporate Level 2 and Level 3 fields into the ``Document`` field of the Transaction object. Below is an example JSON transaction object that includes Level 2 and 3 fields.
```json
{
  "Amount": "3225.00",
  "Tender": "CreditCard",
  "Type": "Sale",
  "Customer": "ARRONFIT0005",

  ... ...

  "Document": {
    "Head": {
      "InvoiceNumber": "INV14-98870",
      "PONumber": "PUR14-009872",
      "DiscountAmount": "200.00",
      "DutyAmount": "0.00",
      "FreightAmount": "24.00",
      "HandlingAmount": "20.00",
      "TaxExempt": "N",
      "TaxAmount": "400.00",
      "ShipFromZip": "92806",
      "ShipToZip": "92806",
      "OrderDate": "01/01/2014",
      "VATTaxAmount": "",
      "VATTaxRate": ""
    },
    "Lines": [
      {
        "ItemCommodityCode": "24X BIKE",
        "ItemProdCode": "B872",
        "ItemUPC": "B872",
        "ItemUOM": "SET",
        "ItemDesc": "Mountain Bicycle",
        "ItemAmount": "2000.00",
        "ItemCost": "112.00",
        "ItemDiscount": "100.00",
        "ItemFreightAmount": "12.00",
        "ItemHandlingAmount": "10.00",
        "ItemQuantity": "10",
      },
      {
        "ItemCommodityCode": "12X BIKE",
        "ItemProdCode": "B0654",
        "ItemUPC": "B0654",
        "ItemUOM": "SET",
        "ItemDesc": "City Bicycle",
        "ItemAmount": "2000.00",
        "ItemCost": "80.00",
        "ItemDiscount": "100.00",
        "ItemFreightAmount": "12.00",
        "ItemHandlingAmount": "10.00",
        "ItemQuantity": "20",
      }
    ]
  }
}
```
## Usage
The table below describes the requirements for various Level 2 fields.

| Fileds             | How Data must be entered|
| -------------------| :-----------------------|
| InvoiceNumber      | Must not be all spaces or zero|
| PONumber           | Must not be all spaces or zero|
| TaxExempt          | ``Y`` or ``N``               |
| TaxAmount          | No comma and must be greater than zero once "TaxExempt" is "N". e.g. "4267.00"|
| DiscountAmount     | No comma. Must be equal to the sum of all items' discount amount|
| DutyAmount         | No comma. Must be equal to the sum of all items' duty amount       |
| FreightAmount      | No comma.Must be equal to the sum of all items' freight amount |
| HandlingAmount     | No comma. Must be equal to the sum of all items' handling amount|
| ShipFromZip        | Must not be all spaces or zero|
| ShipToZip          | Must not be all spaces or zero|
| OrderDate          | Must be datetime format|
| VATTaxAmount       |
| VATTaxRate         | 

The table below describes the requirements for Level 3 fields.

| Fileds             | How Data must be entered|
| -------------------| :-----------------------|
| ItemAmount         | Must not be all spaces or all zeros, and last two digits are implied decimal places  | 
| ItemCommodityCode  | Must not be all spaces or all zeros. Refer to document to the right for your industry’s commodity code. | 
| ItemProdCode       | Must not be all spaces or all zeros   | 
| ItemCost           | Must not be all spaces or all zeros. The last four digits are implied decimal places|
| ItemDesc           | Must not be all spaces |
| ItemDiscount       | Must not be all zeros if a discount amount exists and last two digits are implied decimal places. Must be all zeros if discount amount does not exist|
| ItemFreightAmount  | Must not be all zeros if a freight/shipping amount exists and last two digits are implied decimal places. Must be all zeros if freight/shipping amount does not exist |
| ItemHandlingAmount | Must not be all zeros if a handling amount exists and last two digits are implied decimal places. Must be all zeros if handling amount does not exist|
| ItemQuantity       | Must not be all spaces or all zeros. The last four digits are implied decimal places|
| ItemUOM            | Must not be all spaces or all zeros|
| ItemUPC            | Must not be all spaces or all zeros|
 