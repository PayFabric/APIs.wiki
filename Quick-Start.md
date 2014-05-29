#Summary
To start integration with PayFabric, developers will have to pre-configure something on PayFabric portal. The simplest scenario is you are just consuming the **Payment APIs**, in this case, you have to
* [Register a PayFabric Account](#)
* [Define Devices](#)
* [Setup a Gateway Account](#)

However, some organizations may want to integrate their application with PayFabric **Hosted Payment Page** to achieve PCI-DSS certification easily. In case of this, you have additional steps to deal with:
* [Define Themes](#)
* [Apply a Theme To a Device](#)

If your organization is going to send receipt to end customer once a payment is successful or failed, you will configure the recept template:
* [Define Payment Receipt Template](#)

There're complicated cases which level 2&3 fields invovled. You might know some gateways or bank processors offer lower transaction fee if merchants submit level 2 and level 3 fields, however your transactons may be downgraded because some fields are missing. PayFabric is able to help you out by this feature:
* [Prevent Transaction Downgraded](#)


# Register PayFabric Account
R
