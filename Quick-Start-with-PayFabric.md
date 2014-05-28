# Example: A Simple Shopping Cart Checkout
In this section we will introduce a very simple integration example of a web store, so that you can be walked through the whole process. 
Aaron Fitz Electrical is a manufacture who build an online e-commerce web store. What they need is supporting their visitors to purchase products online. The checkout page will integrate with PayFabric Hosted Payment Page, which help to collect credit card payment from end user. Eventually, the mockup for this case scenario is as below,

![-](http://dev-cn.payfabric.com:1888/repository/samplecode/images/1.png)

## Step 1.	Configurations on PayFabric Portal

**Login into PayFabric Portal. **

> The PayFabric URL Address will vary according to the environment you are working with. This is valid both for Hosting Page and API endpoint:

> A.PayFabric Live – [https://www.payfabric.com](https://www.payfabric.com)

> B.PayFabric Sandbox – [https://sandbox.payfabric.com](https://sandbox.payfabric.com)

**Navigate “DEV Central” > “Devices”. On the right pane, create a device named with “eSSS” for the web store as below.**

![-](http://dev-cn.payfabric.com:1888/repository/samplecode/images/2.png)

**Navigate “DEV Central” > “Themes”. On the right pane, create a theme named with “eSSS”. Then attach this theme with the device “eSSS” by clicking button “Set Default Theme”.**

![-](http://dev-cn.payfabric.com:1888/repository/samplecode/images/3.png)

**On the page “Themes”, find and click the button “Set Params” on the bottom. In the popup window, check all options except “No Historycard”. And hit “OK”.**

![-](http://dev-cn.payfabric.com:1888/repository/samplecode/images/4.png)

**Tailor the hosted payment page by writing css code into the text area “Custom.css”. This step is to make sure the payment page only contains a card box. Below is the sample css code.**

```css
    .IssueNumber {display:none}
    .StartDate {display:none}  
    .n-section-head{display:none}  
    .n-trx-paybuttoncontainer {margin-top:0px}  
    #summary {min-height:140px;}  
    #payment {min-height:200px;}
    .historycards {margin:0 0 2px 30px;}
    .Columns fieldset input {margin-bottom:0px;}
    .n-profile-head {display:none}
    #summary {display:none}
    #paybutton {width:42% !important;}
```

**Navigate “Configuration” > “Gateway Account Profiles”. Create a payment gateway account that collect payment. For example, Aaron Fitz Electrical use Paypal. So their gateway account profile looks like below.**

![-](http://dev-cn.payfabric.com:1888/repository/samplecode/images/5.png)

“VeriOne” is the name of this gateway account profile, which is very important in consequence process when working with PayFabric API. Most API calls about transaction will require submitting this name along with attribute named with “SetupId”.

**Great! The configuration on PayFabric Portal is done.**

## Step 2. Obtaining the security token

Only valid PayFabric users can create and process payment transaction via PayFabric. Device ID and Security token are two ways to authenticate themselves. The difference between them is that the security token is valid temporarily. However, Device ID is valid till user invalidates it on PayFabric Portal manually. 
Device ID is suitable for server side coding, whereas security token is for client side programming.
Before you create a new payment transaction, you have to programmatically retrieve a valid security token first.

> Note: [Your Device ID] and [Device Password] in this document is a placeholder for the actual values. You will replace these two strings with the actual, for example, “81ad2f0a-558f-4f8c-53b6-91e999102385|123456YYX”

```c#
public void CreateToken()
{
	var url="https://www.payfabric.com/rest/v1/api/token/create";
	HttpWebRequest httpWebRequest = WebRequest.Create(url) as HttpWebRequest;
	httpWebRequest.ContentType = "application/json; charset=utf-8";
	httpWebRequest.Headers["authorization"] = "[Your Device ID]|[Device Password]";
	HttpWebResponse httpWebResponse = httpWebRequest.GetResponse() as HttpWebResponse;
	Stream responseStream = httpWebResponse.GetResponseStream();
	StreamReader streamReader = new StreamReader(responseStream);
	string result = streamReader.ReadToEnd();
	streamReader.Close();
	responseStream.Close();
	httpWebRequest.Abort();
	httpWebResponse.Close();
}
```

The string format converted from response stream in above call is a JSON string, with following format. The Guid is the retrieved token, which will be used in later steps.
```c#
{
	“Token”: “C21A4908-49E3-4706-A648-1927300D0B9E”
}
```
## Step 3. Integrate Hosted Payment Page

Now, you already get your temporary security token. Normally this security token will valid only 30 minutes, and is one time use as well. Next, you should populate your payment form on your webpage. In our case, e-commerce website wants to embed the PayFabric Hosted Payment Page in an <iframe> on their own checkout page. 
To achieve this, developers are going to set the “src” attribute of the <iframe> element with below URL 
```c#
https://www.payfabric.com/web/v1/transaction/process?key=[trx key]&token=[token]&returnuri=[returnurl]
```

In general, there are three critical parameters in above URL query string

[trx key] - is populated by the API call. To retrieve a valid payment transaction. Below is the sample code to retrieve a transaction key. 
```c#
var url = “https://www.payfabric.com/rest/v1/api/transaction/create";
StringBuilder datastring = new StringBuilder();
datastring.Append("{");
datastring.Append("\"Currency\":\"USD\",");
datastring.Append("\"Customer\":\"AARONFIT0001\",");
datastring.Append("\"Amount\":\"18.88\",");
datastring.Append("\"Type\":\"Sale\",");
datastring.Append("\"SetupId\":\"MyGateway\"");
datastring.Append("}");
byte[] data = System.Text.Encoding.UTF8.GetBytes(datastring.ToString());
httpWebRequest = WebRequest.Create(url) as HttpWebRequest;
httpWebRequest.ContentType = "application/json; charset=utf-8";
httpWebRequest.Headers["authorization"] = [Token]; 
httpWebRequest.Method = "POST";
httpWebRequest.ContentLength = data.Length;
Stream stream = httpWebRequest.GetRequestStream();
stream.Write(data, 0, data.Length);
stream.Close();
httpWebResponse = httpWebRequest.GetResponse() as HttpWebResponse;
responseStream = httpWebResponse.GetResponseStream();
```
There are at least 5 fields you have to submit to PayFabric API to populate a transaction key. Developer collects these fields from e-commerce application. They are 
* “Currency” – Currency code. Such as “USD”.
* “Customer” – Unique customer name or id.
* “Amount” – Transaction Amount.
* “Type” – Transaction Type, such as “Sale”, “Book”, and so on.
* “SetupId” – The name of gateway account profile created on PayFabric Portal.

The other two query string parameters are [token] and [returnurl]:
[token] – is the token retrieved in step 2.
[returnurl] – is web page on merchant’s web site. Once PayFabric finish to process the payment transaction, it will return to this page. So that the e-comment web site will receive the signal and do their parts of work.

## Step 4.Verify Transactions on PayFabric Portal
Once payment transactions are processed successfully, they will appear on PayFabric Portal. Navigate “Virtual Terminal” > “Manage Transactions”, you will get a list for all transactions as below.
![-](http://dev-cn.payfabric.com:1888/repository/samplecode/images/6.png)
By clicking the hyper link of each transaction key, a transaction detail page will be opened to display all details of that payment.

## Step 5.	Retrieve transaction response [Optional]
After visitors paid, by default, PayFabric will redirect to its own confirmation page, which will display all these transaction response. But as a 3rd party application, you also have following ways to receive transaction response:
* Set a return URL. This way, PayFabric won’t display its own confirmation page anymore, instead will go to your return URL with the fields of response attached in the query string.
* Set a POST URL. This way, after user processed the transaction, you can get post request in the page you specified.
* If you are a .NET WinForm application, which uses Web browser control, you can grab the control’s navigation URL to be notified.

## Step 6.	Retrieve full transaction data [Optional]
In some cases you want to get back full data of one specific transaction. Here is the sample code to retrieve transaction data. 
```c#
//get trx
var url = "http://www.payfabric.com/rest/v1/api/transaction/[trx_key]";
httpWebRequest = WebRequest.Create(url) as HttpWebRequest;
httpWebRequest.ContentType = "application/json; charset=utf-8";
httpWebRequest.Headers["authorization"] = "[Token]";
httpWebResponse = httpWebRequest.GetResponse() as HttpWebResponse;
responseStream = httpWebResponse.GetResponseStream();
streamReader = new StreamReader(responseStream);
result = streamReader.ReadToEnd();
streamReader.Close();
responseStream.Close();
httpWebRequest.Abort();
httpWebResponse.Close();
httpWebResponse.Close();
```
Below is the expected response that you may receive from PayFabric.
```c#
{
  "Amount": "1.52",
  "BatchNumber": "",
  "Card": {
    "Aba": "",
    "Account": "XXXXXXXXXXXX1111",
    "AccountType": "",
    "Billto": {
      "City": "Saint Helena Island(SC)",
      "Country": "United States(US)",
      "Customer": "",
      "Email": "rena.wu@nodus.com",
      "ID": "00000000-0000-0000-0000-000000000000",
      "Line1": "456asdfadf",
      "Line2": "",
      "Line3": "",
      "ModifiedOn": "1/1/0001 12:00:00 AM",
      "Phone": "",
      "State": "South Carolina(SC)",
      "Zip": "94303"
    },
    "CVC": "XX3",
    "CardHolder": {
      "DriverLicense": "",
      "FirstName": "kirthi",
      "LastName": "bu",
      "MiddleName": "",
      "SSN": ""
    },
    "CardName": "Visa",
    "CheckNumber": "",
    "Customer": "AARONFIT0001",
    "ExpDate": "0125",
    "GPAddressCode": "",
    "GatewayToken": "",
    "ID": "00000000-0000-0000-0000-000000000000",
    "Identifier": "",
    "IsDefaultCard": false,
    "IsLocked": false,
    "IsSaveCard": false,
    "IssueNumber": "",
    "ModifiedOn": "1/1/0001 12:00:00 AM",
    "SetupId": null,
    "StartDate": "",
    "Tender": "CreditCard",
    "UserDefine1": "",
    "UserDefine2": "",
    "UserDefine3": "",
    "UserDefine4": ""
  },
  "Currency": "USD",
  "Customer": "AARONFIT0001",
  "Document": {
    "Head": [
      {
        "Name": "PONumber",
        "Value": ""
      },
      {
        "Name": "Tax Amount",
        "Value": ""
      },
      {
        "Name": "Cust VAT No",
        "Value": ""
      },
      {
        "Name": "Ship-To Zip",
        "Value": ""
      },
      {
        "Name": "Ship-From Zip",
        "Value": ""
      }
    ],
    "Lines": [
      {
        "Columns": [
          {
            "Name": "ItemQuantity",
            "Value": "2"
          },
          {
            "Name": "ItemUPC",
            "Value": "24X IDE"
          },
          {
            "Name": "ItemDesc",
            "Value": ""
          },
          {
            "Name": "ItemUOM",
            "Value": ""
          },
          {
            "Name": "ItemCost",
            "Value": "30"
          },
          {
            "Name": "ItemCommodityCode",
            "Value": "24XIDE"
          },
          {
            "Name": "ItemTaxRate",
            "Value": "1"
          },
          {
            "Name": "ItemTaxAmount",
            "Value": "5"
          },
          {
            "Name": "ItemDiscount",
            "Value": "3"
          },
          {
            "Name": "ItemAmount",
            "Value": ""
          },
          {
            "Name": "ItemProdCode",
            "Value": ""
          }
        ],
        "UserDefined": []
      }
    ],
    "UserDefined": []
  },
  "Key": "aTrx_140403095482",
  "MSO_EngineGUID": "ed0d1800-2e9b-4527-afee-181512c06784",
  "ModifiedOn": "4/3/2014 1:02:42 AM",
  "PayDate": "",
  "ReqAuthCode": "",
  "ReqOriginid": "",
  "ReqTrxTag": "",
  "SetupId": "PayFlowProCredit",
  "Shipto": {
    "City": "Saint Helena Island(SC)",
    "Country": "United States(US)",
    "Customer": "",
    "Email": "rena.wu@nodus.com",
    "ID": "601c603f-47bb-4940-bf0a-449168a06f8f",
    "Line1": "456asdfadf",
    "Line2": "",
    "Line3": "",
    "ModifiedOn": "1/1/0001 12:00:00 AM",
    "Phone": "",
    "State": "South Carolina(SC)",
    "Zip": "94303"
  },
  "Tender": "CreditCard",
  "TrxResponse": {
    "AVSAddressResponse": "",
    "AVSZipResponse": "",
    "AuthCode": "",
    "CVV2Response": "",
    "IAVSAddressResponse": "",
    "Message": "",
    "OriginationID": "",
    "RespTrxTag": "",
    "ResultCode": "",
    "Status": "UnProcess",
    "TAXml": "",
    "TrxDate": null,
    "TrxKey": "aTrx_140403095482"
  },
  "TrxUserDefine1": "",
  "TrxUserDefine2": "",
  "TrxUserDefine3": "",
  "TrxUserDefine4": "",
  "Type": "Sale"
}
```