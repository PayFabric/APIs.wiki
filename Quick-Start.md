#Summary
To start integration with PayFabric, developers will have to pre-configure something on PayFabric portal. The simplest scenario is you are just consuming the **Payment APIs**, in this case, you have to
* [Register a PayFabric Account](#register)
* [Define Devices](#)
* [Setup a Gateway Account](#)

If your organization is going to send receipt to end customer once a payment is successful or failed, you will configure the recept template:
* [Define Payment Receipt Template](#)

However, some organizations may want to integrate their application with PayFabric **Hosted Payment Page** to achieve PCI-DSS certification easily. In case of this, you have additional steps to deal with:
* [Define Themes](#)
* [Apply a Theme To a Device](#)

There're complicated cases which level 2&3 fields invovled. You might know some gateways or bank processors offer lower transaction fee if merchants submit level 2 and level 3 fields, however your transactons may be downgraded because some fields are missing. PayFabric is able to help you out by this feature:
* [Configure L2/3 Fields Default](#)


# [Register PayFabric Account](#register)
The process of registering an account of PayFabric is almost the same with other web applications in general. You will navigate your browser to https://sandbox.payfabric.com or https://www.payfabric.com, click sign up link, and populate all necessary fields of registration form to submit. Later, you will receive an activation email from support@payfabric.com, which contains an activation link you have to confirm your registration. If everything goes fine, you can login PayFabric portal with your activated account.

# [Define Devices](#definedevice)
You may want to go back [Glossary](https://github.com/PayFabric/API-Samples/wiki#glossary) to review the concepts of "Device ID" and "Device Password". Developers have to create at least one device before consuming Payment APIs. 

# [Setup Gateway Account](#gatewayaccount)
