#Summary
To start integration with PayFabric, developers will have to pre-configure something on PayFabric portal. The simplest scenario is you are just consuming the **Payment APIs**, in this case, you have to
* Register a PayFabric account
* Define devices
* Setup a gateway account profile

However, some organizations may want to integrate their application with PayFabric **Hosted Payment Page** to achieve PCI-DSS certification easily. In case of this, you have additional steps to deal with:
* Define themes
* Apply a theme to a device

If your organization is going to send receipt to end customer once a payment is successful or failed, you will configure the recept template:
* Define payment receipt template

At last, there're more complicated cases in the business world which involve level 2&3 fields. You must know some gateways or bank processors are offering lower rate if you submit level 2 and level 3 fields, however your transactons may be downgraded because some fields are missing. PayFabric is able to help you out by this feature:
* Prevent transaction downgraded

