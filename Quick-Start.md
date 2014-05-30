#Summary
To start integration with PayFabric, developers will have to pre-configure something on PayFabric portal. The simplest scenario is you are just consuming the **Payment APIs**, in this case, you have to
* [Register a PayFabric Account](#register)
* [Define Devices](#)
* [Setup a Gateway Account](#)

## [Register PayFabric Account](#register)
The process of registering an account of PayFabric is almost the same with other web applications in general. You will navigate your browser to ``https://sandbox.payfabric.com`` or ``https://www.payfabric.com``, click sign up link, and populate all necessary fields of registration form to submit. Later, you will receive an activation email from support@payfabric.com, which contains an activation link you have to confirm your registration. If everything goes fine, you can login PayFabric portal with your activated account.

## [Define Devices](#definedevice)
You may want to go back [Glossary](https://github.com/PayFabric/API-Samples/wiki#glossary) to review the concepts of "Device ID" and "Device Password". Developers have to create at least one device before consuming Payment APIs. To populate a new Device ID, navigate through **Main > DEV Central > Devices**. Below screen is what you will get if everything goes fine.

device.jpg goes here >>>

By clicking "Generate" button on the top left corner, the data entry form will be displayed. And you will populate the "Device Name", "Password", and "Confirm Password". Once you successfully submitting the new record, a Device ID will be created and displayed in the gridview below. 

> Please keep your device id and password secure. If it's possible, you will want to change the device password periodically to improve the security level.


## [Setup Gateway Account](#gatewayaccount)
Merchant's gateway account information has to be encrypted and stored into PayFabric before any payment transaction can be successfully submitted onto. By navigating through **Main > Configuration > Gateway Account Profiles**, you can open the page to create new gateway account profile just like below.

Gateway1.jpg goes here >>>

By clicking the button "Create", the below screen is displayed to you. You will populate all fields in the form.

gateway2.png goes here >>>

The 4 fields above the section "Gateway Fields" are required by PayFabric system, whereas, those fields within the "Gateway Fields" section are required by gateway. So that, for different gateways, the gateway fields are totally different. The explanation of PayFabric fields are as below, and we will introduce the gateway fields in seperate chapters.

| Field                | Definition   | 
| :--------------------|:-------------| 
| Name          | Gateway account profile name to identify the record. Must be unique. | 
| Connector     | Corresponding to payment gateways supported by PayFabric | 
| Processor     | Filtered by Connector. These are corresponding to the bank processors belong to a specific payment gateway. |
| Card Class    | Credit or ECheck. These are tender types this connector and process can support.|  

By picking up one connector, "Gateway Fields" section is displayed right away, which merchant will populate the neccessary fields. The details for the gateway fields are beyond the scope of this page, however you can drill down to them in [Gateway Fields Guide](#).

# Extended Configurations
PayFabric offers addtional services depending on your business scenarios. For example, if your organization is going to send receipt to end customer once a payment is successful or failed, you will configure the recept template:
* [Define Payment Receipt Template](#receipttemplate)

Another example is some organizations may want to integrate their application with PayFabric **Hosted Payment Page** to achieve PCI-DSS certification easily. In case of this, you have additional steps to deal with:
* [Define Themes](#definetheme)
* [Apply a Theme To a Device](#applytheme)

There're more complicated cases which level 2&3 fields invovled. You might know some gateways or bank processors offer lower transaction fee if merchants submit level 2 and level 3 fields, however your transactons may be downgraded because some fields are missing. PayFabric is able to help you out by this feature:
* [Configure L2/3 Fields Default](#)

## Payment Receipt Template
PayFabric is able to send payment receipt by email directly to end customers. This is not a required configuration, however mearchants can start this service at any time. 