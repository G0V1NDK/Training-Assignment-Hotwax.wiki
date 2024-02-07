# Order Activity(GITHUB)

## Activity 1
- Order Id: HWMDEMO1000
- Order Status: Created
- Order Items: any two products from catalog.
- Order Items Status: Created
- Customer Name: Mark Tailor
- Shipping Address: HotWax Media Inc. 136 S MAIN ST #A200 Salt Lake City, UT, USA
- Zip: 84101
- Phone: 877.736.4080
- Email Address: mark.tailor@hotwaxmedia.com
- Shipping Method: UPS Ground
- Billing Method: Credit Card - Visa 4111 1111 1111 1111
- Billing Address: HotWax Media Inc. 136 S MAIN ST #A200 Salt Lake City, UT, USA
- Zip: 84101

```xml

<!--Party-->
<Party createdByUserLogin="admin" createdDate="2024-01-23 10:17:04.18" createdStamp="2024-01-23 10:17:04.181" createdTxStamp="2024-01-23 10:17:04.18" lastModifiedByUserLogin="admin" lastModifiedDate="2024-01-23 10:17:04.18" lastUpdatedStamp="2024-02-01 20:33:23.334" lastUpdatedTxStamp="2024-02-01 20:33:23.164" partyId="10022" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/> </entity-engine-xml>
<!--Person-->
<Person createdStamp="2024-01-23 10:17:04.191" createdTxStamp="2024-01-23 10:17:04.18" firstName="Mark" lastName="Tailor" lastUpdatedStamp="2024-02-01 20:33:23.323" lastUpdatedTxStamp="2024-02-01 20:33:23.164" oldMaritalStatus="Y" partyId="10022"/> </entity-engine-xml>
<!--Party Role-->
<PartyRole createdStamp="2024-02-05 15:21:29.969" createdTxStamp="2024-02-05 15:21:29.92" lastUpdatedStamp="2024-02-05 15:21:29.969" lastUpdatedTxStamp="2024-02-05 15:21:29.92" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/> 
<!--User Login-->
<UserLogin createdStamp="2024-01-23 10:25:41.092" createdTxStamp="2024-01-23 10:25:41.087" currentPassword="$SHA$l4/hiSRX0lXWBJ$lsZCGf_cdl6s-XRvFoWkHRJsP_M" enabled="Y" lastUpdatedStamp="2024-01-23 15:57:16.555" lastUpdatedTxStamp="2024-01-23 15:57:16.555" partyId="10022" requirePasswordChange="N" successiveFailedLogins="1" userLoginId="jhon12"/> 
<!--Contact mech-->
<ContactMech contactMechId="10041" contactMechTypeId="POSTAL_ADDRESS" createdStamp="2024-02-05 10:49:17.223" createdTxStamp="2024-02-05 10:49:17.139" lastUpdatedStamp="2024-02-05 10:49:17.223" lastUpdatedTxStamp="2024-02-05 10:49:17.139"/> 
<ContactMech contactMechId="10040" contactMechTypeId="POSTAL_ADDRESS" createdStamp="2024-02-05 10:49:17.223" createdTxStamp="2024-02-05 10:49:17.139" lastUpdatedStamp="2024-02-05 10:49:17.223" lastUpdatedTxStamp="2024-02-05 10:49:17.139"/> 
<ContactMech contactMechId="10042" contactMechTypeId="TELECOM_NUMBER" createdStamp="2024-02-05 10:49:50.253" createdTxStamp="2024-02-05 10:49:50.165" lastUpdatedStamp="2024-02-05 10:49:50.253" lastUpdatedTxStamp="2024-02-05 10:49:50.165"/>
<!--Postal Address-->
<PostalAddress address1="HotWax Media Inc." address2="136 S MAIN ST #A200" city="Salt Lake City" contactMechId="10041" countryGeoId="USA" createdStamp="2024-02-05 10:49:17.224" createdTxStamp="2024-02-05 10:49:17.139" lastUpdatedStamp="2024-02-05 10:49:17.224" lastUpdatedTxStamp="2024-02-05 10:49:17.139" postalCode="84101" stateProvinceGeoId="AA"/>
<PostalAddress address1="HotWax Media Inc." address2="136 S MAIN ST #A200" city="Salt Lake City" contactMechId="10040" countryGeoId="USA" createdStamp="2024-02-05 10:48:54.46" createdTxStamp="2024-02-05 10:48:54.336" lastUpdatedStamp="2024-02-05 10:48:54.46" lastUpdatedTxStamp="2024-02-05 10:48:54.336" postalCode="84101" stateProvinceGeoId="AA"/> 
<!--Telcom Number-->
<TelecomNumber areaCode="736" contactMechId="10042" contactNumber="4080" countryCode="877" createdStamp="2024-02-05 10:49:50.254" createdTxStamp="2024-02-05 10:49:50.165" lastUpdatedStamp="2024-02-05 10:49:50.254" lastUpdatedTxStamp="2024-02-05 10:49:50.165"/>
<!--Party Contach Mech-->
<PartyContactMech contactMechId="10041" createdStamp="2024-02-05 10:49:17.266" createdTxStamp="2024-02-05 10:49:17.139" fromDate="2024-02-05 10:49:17.265" lastUpdatedStamp="2024-02-05 10:49:17.266" lastUpdatedTxStamp="2024-02-05 10:49:17.139" partyId="10022"/>
<PartyContactMech contactMechId="10040" createdStamp="2024-02-05 10:48:54.484" createdTxStamp="2024-02-05 10:48:54.336" fromDate="2024-02-05 10:48:54.481" lastUpdatedStamp="2024-02-05 10:48:54.484" lastUpdatedTxStamp="2024-02-05 10:48:54.336" partyId="10022"/>
<PartyContactMech contactMechId="10042" createdStamp="2024-02-05 10:48:54.484" createdTxStamp="2024-02-05 10:48:54.336" fromDate="2024-02-05 10:48:54.481" lastUpdatedStamp="2024-02-05 10:48:54.484" lastUpdatedTxStamp="2024-02-05 10:48:54.336" partyId="10022"/>
<!--Party Contach Mech Purpose-->
<PartyContactMechPurpose contactMechId="10041" contactMechPurposeTypeId="BILLING_LOCATION" createdStamp="2024-02-05 10:49:17.26" createdTxStamp="2024-02-05 10:49:17.139" fromDate="2024-02-05 10:49:17.235" lastUpdatedStamp="2024-02-05 10:49:17.26" lastUpdatedTxStamp="2024-02-05 10:49:17.139" partyId="10022"/> 
<PartyContactMechPurpose contactMechId="10040" contactMechPurposeTypeId="SHIPPING_LOCATION" createdStamp="2024-02-05 10:48:54.49" createdTxStamp="2024-02-05 10:48:54.336" fromDate="2024-01-23 10:33:06.71" lastUpdatedStamp="2024-02-05 10:48:54.49" lastUpdatedTxStamp="2024-02-05 10:48:54.336" partyId="10022"/>
<!--Order Header-->
<OrderHeader createdBy="jhon12" createdStamp="2024-02-05 11:06:30.0" createdTxStamp="2024-02-05 11:06:30.0" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" lastUpdatedStamp="2024-02-05 15:40:14.228" lastUpdatedTxStamp="2024-02-05 15:40:14.228" orderDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1000" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_CREATED"/> </entity-engine-xml>
<!--Order Role-->
<OrderRole createdStamp="2024-02-05 15:55:38.536" createdTxStamp="2024-02-05 15:55:38.533" lastUpdatedStamp="2024-02-05 15:55:38.536" lastUpdatedTxStamp="2024-02-05 15:55:38.533" orderId="HWMDEMO1000" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/> </entity-engine-xml>
<!--Order Item-->
    <!--Item-1-->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:44:55.412" lastUpdatedTxStamp="2024-02-05 15:44:55.379" orderId="HWMDEMO1000" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_CREATED" unitPrice="920.000"/> </entity-engine-xml>
    <!--Item - 2-->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:48:22.908" lastUpdatedTxStamp="2024-02-05 15:48:22.9" orderId="HWMDEMO1000" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_CREATED" unitPrice="920.000"/> </entity-engine-xml>
<!--Order Contact Mech-->
<OrderContactMech contactMechId="10040" contactMechPurposeTypeId="SHIPPING_LOCATION" createdStamp="2024-02-05 16:37:41.874" createdTxStamp="2024-02-05 16:37:41.873" lastUpdatedStamp="2024-02-05 16:37:41.874" lastUpdatedTxStamp="2024-02-05 16:37:41.873" orderId="HWMDEMO1000"/> 
<OrderContactMech contactMechId="10042" contactMechPurposeTypeId="PHONE_BILLING" createdStamp="2024-02-05 16:38:06.747" createdTxStamp="2024-02-05 16:38:06.746" lastUpdatedStamp="2024-02-05 16:38:06.747" lastUpdatedTxStamp="2024-02-05 16:38:06.746" orderId="HWMDEMO1000"/>
<!--Order Item Ship Group Assoc-->
<OrderItemShipGroupAssoc createdStamp="2024-02-05 19:16:12.396" createdTxStamp="2024-02-05 19:16:12.394" lastUpdatedStamp="2024-02-05 19:16:12.396" lastUpdatedTxStamp="2024-02-05 19:16:12.394" orderId="HWMDEMO1000" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00001"/> </entity-engine-xml>
<!--Order Item Ship Group-->
<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="10040" createdStamp="2024-02-05 18:00:17.0" createdTxStamp="2024-02-05 18:00:17.0" isGift="N" lastUpdatedStamp="2024-02-05 18:33:43.782" lastUpdatedTxStamp="2024-02-05 18:33:43.777" maySplit="N" orderId="HWMDEMO1000" shipGroupSeqId="00001" shipmentMethodTypeId="GROUND"/> </entity-engine-xml>
<!--Order Payment Preference-->
<OrderPaymentPreference createdStamp="2024-02-05 19:10:47.165" createdTxStamp="2024-02-05 19:10:47.164" lastUpdatedStamp="2024-02-05 19:10:47.165" lastUpdatedTxStamp="2024-02-05 19:10:47.164" orderId="HWMDEMO1000" orderItemSeqId="101" orderPaymentPreferenceId="pay1000" paymentMethodId="10021" paymentMethodTypeId="CREDIT_CARD" shipGroupSeqId="00001" statusId="PAYMENT_SETTLED"/> </entity-engine-xml>
<!--Payment Method-->
<PaymentMethod createdStamp="2024-02-05 10:53:14.244" createdTxStamp="2024-02-05 10:53:14.217" fromDate="2024-02-05 10:53:14.242" lastUpdatedStamp="2024-02-05 10:53:14.244" lastUpdatedTxStamp="2024-02-05 10:53:14.217" partyId="10022" paymentMethodId="10021" paymentMethodTypeId="CREDIT_CARD"/>
<!--Credit Card-->
<CreditCard cardNumber="4111111111111111" cardType="CCT_VISA" contactMechId="10040" createdStamp="2024-02-05 10:53:14.245" createdTxStamp="2024-02-05 10:53:14.217" expireDate="02/2028" firstNameOnCard="Mark" lastNameOnCard="Tailor" lastUpdatedStamp="2024-02-05 10:53:14.245" lastUpdatedTxStamp="2024-02-05 10:53:14.217" paymentMethodId="10021" titleOnCard="Mr."/>

```

![image](https://github.com/G0V1NDK/Training-Assignment-Hotwax/assets/83280091/f2d1a939-56ea-4365-8c7a-c267903cf30b)


## Activity 2
- Order Id: HWMDEMO1001
- Order Status: Approved
- Order Items: any two products from catalog.
- Order Items Status: Approved
- Customer Name: Mark Tailor
- Shipping Address: HotWax Media Inc. 136 S MAIN ST #A200 Salt Lake City, UT, USA
- Zip: 84101
- Phone: 877.736.4080
- Email Address: mark.tailor@hotwaxmedia.com
- Shipping Method: UPS Ground
- Billing Method: Credit Card - Discover
- Billing Address: HotWax Media Inc. 136 S MAIN ST #A200 Salt Lake City, UT, USA
- Zip: 84101

```xml

<!-- Party-->   
<Party createdByUserLogin="admin" createdDate="2024-01-23 10:17:04.18" createdStamp="2024-01-23 10:17:04.181" createdTxStamp="2024-01-23 10:17:04.18" lastModifiedByUserLogin="admin" lastModifiedDate="2024-01-23 10:17:04.18" lastUpdatedStamp="2024-02-01 20:33:23.334" lastUpdatedTxStamp="2024-02-01 20:33:23.164" partyId="10022" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/>

<!-- Person -->
<Person createdStamp="2024-01-23 10:17:04.191" createdTxStamp="2024-01-23 10:17:04.18" firstName="Mark" lastName="Tailor" lastUpdatedStamp="2024-02-01 20:33:23.323" lastUpdatedTxStamp="2024-02-01 20:33:23.164" oldMaritalStatus="Y" partyId="10022"/>

<!--Order header-->
<OrderHeader createdBy="jhon12" createdStamp="2024-02-05 11:06:30.0" createdTxStamp="2024-02-05 11:06:30.0" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" lastUpdatedStamp="2024-02-05 15:40:14.228" lastUpdatedTxStamp="2024-02-05 15:40:14.228" orderDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1001" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_APPROVED"/>

<!-- Order Role -->
<OrderRole createdStamp="2024-02-05 15:55:38.536" createdTxStamp="2024-02-05 15:55:38.533" lastUpdatedStamp="2024-02-05 15:55:38.536" lastUpdatedTxStamp="2024-02-05 15:55:38.533" orderId="HWMDEMO1001" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/>

<!-- Order Item -->
    <!-- Item-1 -->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:44:55.412" lastUpdatedTxStamp="2024-02-05 15:44:55.379" orderId="HWMDEMO1001" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_APPROVED" unitPrice="920.000"/>
    <!-- Item - 2 -->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:48:22.908" lastUpdatedTxStamp="2024-02-05 15:48:22.9" orderId="HWMDEMO1001" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_APPROVED" unitPrice="920.000"/>

<!-- Order Item Ship Group -->
<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="10040" createdStamp="2024-02-05 18:00:17.0" createdTxStamp="2024-02-05 18:00:17.0" isGift="N" lastUpdatedStamp="2024-02-05 18:33:43.782" lastUpdatedTxStamp="2024-02-05 18:33:43.777" maySplit="N" orderId="HWMDEMO1001" shipGroupSeqId="00002" shipmentMethodTypeId="GROUND"/>

<!-- Order Item Ship Group Assoc -->
<OrderItemShipGroupAssoc createdStamp="2024-02-05 19:16:12.396" createdTxStamp="2024-02-05 19:16:12.394" lastUpdatedStamp="2024-02-05 19:16:12.396" lastUpdatedTxStamp="2024-02-05 19:16:12.394" orderId="HWMDEMO1001" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00002"/>
<OrderItemShipGroupAssoc createdStamp="2024-02-05 19:16:12.396" createdTxStamp="2024-02-05 19:16:12.394" lastUpdatedStamp="2024-02-05 19:16:12.396" lastUpdatedTxStamp="2024-02-05 19:16:12.394" orderId="HWMDEMO1001" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00002"/>

<!-- Order Payment Preference -->
<OrderPaymentPreference createdStamp="2024-02-05 19:10:47.165" createdTxStamp="2024-02-05 19:10:47.164" lastUpdatedStamp="2024-02-05 19:10:47.165" lastUpdatedTxStamp="2024-02-05 19:10:47.164" orderId="HWMDEMO1001" orderItemSeqId="101" orderPaymentPreferenceId="pay1001" paymentMethodId="10030" paymentMethodTypeId="CREDIT_CARD" shipGroupSeqId="00002" statusId="PAYMENT_SETTLED"/>
<OrderPaymentPreference createdStamp="2024-02-05 19:10:47.165" createdTxStamp="2024-02-05 19:10:47.164" lastUpdatedStamp="2024-02-05 19:10:47.165" lastUpdatedTxStamp="2024-02-05 19:10:47.164" orderId="HWMDEMO1001" orderItemSeqId="102" orderPaymentPreferenceId="pay1001" paymentMethodId="10030" paymentMethodTypeId="CREDIT_CARD" shipGroupSeqId="00002" statusId="PAYMENT_SETTLED"/>

<!-- Order Contact Mech -->
<OrderContactMech contactMechId="10030" contactMechPurposeTypeId="SHIPPING_LOCATION" createdStamp="2024-02-06 18:40:40.749" createdTxStamp="2024-02-06 18:40:40.742" lastUpdatedStamp="2024-02-06 18:40:40.749" lastUpdatedTxStamp="2024-02-06 18:40:40.742" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10042" contactMechPurposeTypeId="PHONE_BILLING" createdStamp="2024-02-05 16:38:06.747" createdTxStamp="2024-02-05 16:38:06.746" lastUpdatedStamp="2024-02-05 16:38:06.747" lastUpdatedTxStamp="2024-02-05 16:38:06.746" orderId="HWMDEMO1001"/>

<!-- Credit Card -->
<CreditCard cardNumber="6011111111111117" cardType="CCT_DISCOVER" contactMechId="10040" createdStamp="2024-02-05 19:52:47.942" createdTxStamp="2024-02-05 19:52:47.882" expireDate="04/2027" firstNameOnCard="Mark" lastNameOnCard="Tailor" lastUpdatedStamp="2024-02-05 19:52:47.942" lastUpdatedTxStamp="2024-02-05 19:52:47.882" paymentMethodId="10030" titleOnCard="Mr."/>
</entity-engine-xml>   

```
![image](https://github.com/G0V1NDK/Training-Assignment-Hotwax/assets/83280091/10073cdd-94dc-45b2-b1a0-c98e0c45f9bb)

## Activity 3
- Order Id: HWMDEMO1002
- Order Status: Cancelled
- Order Items: any two products from the catalog.
- Order Items Status: Cancelled
- Customer Name: Mark Tailor
- Shipping Address: HotWax Media Inc. 136 S MAIN ST #A200 Salt Lake City, UT, USA
- Zip: 84101
- Phone: 877.736.4080
- Email Address: mark.tailor@hotwaxmedia.com
- Shipping Method: FEDEX Ground
- Billing Method: COD
- Billing Address: HotWax Media Inc. 136 S MAIN ST #A200 Salt Lake City, UT, USA
- Zip: 84101

```xml

<!--Order header-->
<OrderHeader createdBy="jhon12" createdStamp="2024-02-05 11:06:30.0" createdTxStamp="2024-02-05 11:06:30.0" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" lastUpdatedStamp="2024-02-05 15:40:14.228" lastUpdatedTxStamp="2024-02-05 15:40:14.228" orderDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1002" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_CANCELLED"/>

<!-- Order Role -->
<OrderRole createdStamp="2024-02-05 15:55:38.536" createdTxStamp="2024-02-05 15:55:38.533" lastUpdatedStamp="2024-02-05 15:55:38.536" lastUpdatedTxStamp="2024-02-05 15:55:38.533" orderId="HWMDEMO1002" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/>

<!-- Order Item -->
    <!-- Item-1 -->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:44:55.412" lastUpdatedTxStamp="2024-02-05 15:44:55.379" orderId="HWMDEMO1002" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_CANCELLED" unitPrice="920.000"/>
    <!-- Item - 2 -->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:48:22.908" lastUpdatedTxStamp="2024-02-05 15:48:22.9" orderId="HWMDEMO1002" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_CANCELLED" unitPrice="920.000"/>

<!-- Order Item Ship Group -->
<OrderItemShipGroup carrierPartyId="FEDEX" carrierRoleTypeId="CARRIER" contactMechId="10040" createdStamp="2024-02-05 18:00:17.0" createdTxStamp="2024-02-05 18:00:17.0" isGift="N" lastUpdatedStamp="2024-02-05 18:33:43.782" lastUpdatedTxStamp="2024-02-05 18:33:43.777" maySplit="N" orderId="HWMDEMO1002" shipGroupSeqId="00003" shipmentMethodTypeId="GROUND"/>

<!-- Order Item Ship Group Assoc -->
<OrderItemShipGroupAssoc createdStamp="2024-02-05 19:16:12.396" createdTxStamp="2024-02-05 19:16:12.394" lastUpdatedStamp="2024-02-05 19:16:12.396" lastUpdatedTxStamp="2024-02-05 19:16:12.394" orderId="HWMDEMO1002" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00003"/>
<OrderItemShipGroupAssoc createdStamp="2024-02-05 19:16:12.396" createdTxStamp="2024-02-05 19:16:12.394" lastUpdatedStamp="2024-02-05 19:16:12.396" lastUpdatedTxStamp="2024-02-05 19:16:12.394" orderId="HWMDEMO1002" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00003"/>

<!-- Order Contact Mech -->
<OrderContactMech contactMechId="10040" contactMechPurposeTypeId="SHIPPING_LOCATION" createdStamp="2024-02-05 16:37:41.874" createdTxStamp="2024-02-05 16:37:41.873" lastUpdatedStamp="2024-02-05 16:37:41.874" lastUpdatedTxStamp="2024-02-05 16:37:41.873" orderId="HWMDEMO1000"/> 
<OrderContactMech contactMechId="10042" contactMechPurposeTypeId="PHONE_BILLING" createdStamp="2024-02-05 16:38:06.747" createdTxStamp="2024-02-05 16:38:06.746" lastUpdatedStamp="2024-02-05 16:38:06.747" lastUpdatedTxStamp="2024-02-05 16:38:06.746" orderId="HWMDEMO1000"/>

<!-- Payment Method -->
<PaymentMethod createdStamp="2024-02-06 11:25:01.977" createdTxStamp="2024-02-06 11:25:01.974" fromDate="2024-02-06 00:00:00.0" lastUpdatedStamp="2024-02-06 11:25:01.977" lastUpdatedTxStamp="2024-02-06 11:25:01.974" partyId="10022" paymentMethodId="cash102" paymentMethodTypeId="CASH"/>

<!-- Order Payment Preference -->
<OrderPaymentPreference createdStamp="2024-02-05 19:10:47.165" createdTxStamp="2024-02-05 19:10:47.164" lastUpdatedStamp="2024-02-05 19:10:47.165" lastUpdatedTxStamp="2024-02-05 19:10:47.164" orderId="HWMDEMO1002" orderItemSeqId="101" orderPaymentPreferenceId="pay1003" paymentMethodId="cash102" paymentMethodTypeId="CASH" shipGroupSeqId="00003" statusId="PAYMENT_NOT_RECEIVED"/>
<OrderPaymentPreference createdStamp="2024-02-05 19:10:47.165" createdTxStamp="2024-02-05 19:10:47.164" lastUpdatedStamp="2024-02-05 19:10:47.165" lastUpdatedTxStamp="2024-02-05 19:10:47.164" orderId="HWMDEMO1002" orderItemSeqId="102" orderPaymentPreferenceId="pay1003" paymentMethodId="cash102" paymentMethodTypeId="CASH" shipGroupSeqId="00003" statusId="PAYMENT_NOT_RECEIVED"/>
</entity-engine-xml>   

```
![image](https://github.com/G0V1NDK/Training-Assignment-Hotwax/assets/83280091/a1a95c25-930a-4d0b-9293-d433715f9cf1)


## Activity 4
* Order Id: HWMDEMO1003
* Order Status: Completed
* Order Items: any two products from catalog.
* Order Items Status: Completed
* Customer Name: Mark Tailor
* Shipping Address: HotWax Media Inc. 307 W 200 S Suite 4003 Salt Lake City, UT
* Zip: 84101
* Phone: 888.405.2667
* Email Address: [mark.tailor@hotwaxmedia.com](mailto:mark.tailor@hotwaxmedia.com)
* Shipping Method: UPS Ground
* Billing Method: Credit Card - AMEX
* Billing Address: HotWax Media Inc. 307 W 200 S Suite 4003 Salt Lake City, UT
* Zip: 84101
* Phone: 888.405.2667

* OrderShipment:
* shipmentId: HwmDemo1000

```xml

<!--Order header  -->
<OrderHeader createdBy="jhon12" createdStamp="2024-02-05 11:06:30.0" createdTxStamp="2024-02-05 11:06:30.0" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" lastUpdatedStamp="2024-02-05 15:40:14.228" lastUpdatedTxStamp="2024-02-05 15:40:14.228" orderDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1003" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_COMPLETED"/>

<!-- Contact Mech -->
<ContactMech contactMechId="10051" contactMechTypeId="POSTAL_ADDRESS" createdStamp="2024-02-06 12:07:05.311" createdTxStamp="2024-02-06 12:07:05.191" lastUpdatedStamp="2024-02-06 12:07:05.311" lastUpdatedTxStamp="2024-02-06 12:07:05.191"/>
<ContactMech contactMechId="10052" contactMechTypeId="TELECOM_NUMBER" createdStamp="2024-02-06 12:08:18.823" createdTxStamp="2024-02-06 12:08:18.729" lastUpdatedStamp="2024-02-06 12:08:18.823" lastUpdatedTxStamp="2024-02-06 12:08:18.729"/>

<!-- Postal Address -->
<PostalAddress address1="HotWax Media Inc." address2="307 W 200 S Suite 4003" city="Salt Lake City" contactMechId="10051" countryGeoId="USA" createdStamp="2024-02-06 12:07:05.318" createdTxStamp="2024-02-06 12:07:05.191" lastUpdatedStamp="2024-02-06 12:07:05.318" lastUpdatedTxStamp="2024-02-06 12:07:05.191" postalCode="84101" stateProvinceGeoId="UT"/>

<!-- TelecomNumber -->
<TelecomNumber areaCode="405" contactMechId="10052" contactNumber="2667" countryCode="888" createdStamp="2024-02-06 12:08:18.826" createdTxStamp="2024-02-06 12:08:18.729" lastUpdatedStamp="2024-02-06 12:08:18.826" lastUpdatedTxStamp="2024-02-06 12:08:18.729"/>

<!-- Order Role -->
<OrderRole createdStamp="2024-02-05 15:55:38.536" createdTxStamp="2024-02-05 15:55:38.533" lastUpdatedStamp="2024-02-05 15:55:38.536" lastUpdatedTxStamp="2024-02-05 15:55:38.533" orderId="HWMDEMO1003" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/>

<!-- Order Item -->
    <!-- Item-1 -->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:44:55.412" lastUpdatedTxStamp="2024-02-05 15:44:55.379" orderId="HWMDEMO1003" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_COMPLETED" unitPrice="920.000"/>
    <!-- Item - 2 -->
    <OrderItem createdStamp="2024-02-05 11:12:05.0" createdTxStamp="2024-02-05 11:12:05.0" lastUpdatedStamp="2024-02-05 15:48:22.908" lastUpdatedTxStamp="2024-02-05 15:48:22.9" orderId="HWMDEMO1003" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_COMPLETED" unitPrice="920.000"/>

<!-- Order Item Ship Group -->
<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="10051" createdStamp="2024-02-05 18:00:17.0" createdTxStamp="2024-02-05 18:00:17.0" isGift="N" lastUpdatedStamp="2024-02-05 18:33:43.782" lastUpdatedTxStamp="2024-02-05 18:33:43.777" maySplit="N" orderId="HWMDEMO1003" shipGroupSeqId="00004" shipmentMethodTypeId="GROUND"/>

<!-- Order Item Ship Group Assoc -->
    <!--item-1-->
    <OrderItemShipGroupAssoc createdStamp="2024-02-05 19:16:12.396" createdTxStamp="2024-02-05 19:16:12.394" lastUpdatedStamp="2024-02-05 19:16:12.396" lastUpdatedTxStamp="2024-02-05 19:16:12.394" orderId="HWMDEMO1003" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00004"/>
    <!--item-2-->
    <OrderItemShipGroupAssoc createdStamp="2024-02-05 19:16:12.396" createdTxStamp="2024-02-05 19:16:12.394" lastUpdatedStamp="2024-02-05 19:16:12.396" lastUpdatedTxStamp="2024-02-05 19:16:12.394" orderId="HWMDEMO1003" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00004"/>

<!-- Order Payment Preference -->
<OrderPaymentPreference createdStamp="2024-02-05 19:10:47.165" createdTxStamp="2024-02-05 19:10:47.164" lastUpdatedStamp="2024-02-05 19:10:47.165" lastUpdatedTxStamp="2024-02-05 19:10:47.164" orderId="HWMDEMO1003" orderItemSeqId="101" orderPaymentPreferenceId="pay1004" paymentMethodId="10031" paymentMethodTypeId="CREDIT_CARD" shipGroupSeqId="00004" statusId="PAYMENT_SETTLED"/>
<OrderPaymentPreference createdStamp="2024-02-05 19:10:47.165" createdTxStamp="2024-02-05 19:10:47.164" lastUpdatedStamp="2024-02-05 19:10:47.165" lastUpdatedTxStamp="2024-02-05 19:10:47.164" orderId="HWMDEMO1003" orderItemSeqId="102" orderPaymentPreferenceId="pay1004" paymentMethodId="10031" paymentMethodTypeId="CREDIT_CARD" shipGroupSeqId="00004" statusId="PAYMENT_SETTLED"/>

<!-- order contact mech -->
<OrderContactMech contactMechId="10051" contactMechPurposeTypeId="SHIPPING_LOCATION" createdStamp="2024-02-07 14:31:42.835" createdTxStamp="2024-02-07 14:31:42.827" lastUpdatedStamp="2024-02-07 14:31:42.835" lastUpdatedTxStamp="2024-02-07 14:31:42.827" orderId="HWMDEMO1002"/> 
<OrderContactMech contactMechId="10052" contactMechPurposeTypeId="SHIPPING_LOCATION" createdStamp="2024-02-07 14:31:49.372" createdTxStamp="2024-02-07 14:31:49.372" lastUpdatedStamp="2024-02-07 14:31:49.372" lastUpdatedTxStamp="2024-02-07 14:31:49.372" orderId="HWMDEMO1002"/>

<!--shipment-->
<Shipment createdStamp="2024-02-06 14:42:26.872" createdTxStamp="2024-02-06 14:42:26.867" lastUpdatedStamp="2024-02-06 14:42:26.872" lastUpdatedTxStamp="2024-02-06 14:42:26.867" primaryOrderId="HWMDEMO1003" primaryShipGroupSeqId="00004" shipmentId="HwmDemo1000" shipmentTypeId="SALES_SHIPMENT" statusId="SHIPMENT_SHIPPED"/>

<!--order shipment-->
<OrderShipment createdStamp="2024-02-06 14:51:11.0" createdTxStamp="2024-02-06 14:51:11.0" lastUpdatedStamp="2024-02-06 15:01:15.717" lastUpdatedTxStamp="2024-02-06 15:01:15.716" orderId="HWMDEMO1003" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00004" shipmentId="HwmDemo1000" shipmentItemSeqId="si101"/> 
<OrderShipment createdStamp="2024-02-06 14:51:11.0" createdTxStamp="2024-02-06 14:51:11.0" lastUpdatedStamp="2024-02-06 15:01:15.717" lastUpdatedTxStamp="2024-02-06 15:01:15.716" orderId="HWMDEMO1003" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00004" shipmentId="HwmDemo1000" shipmentItemSeqId="si101"/> 

<!-- credit Card -->
<CreditCard cardNumber="378282246310005" cardType="CCT_AMERICANEXPRESS" contactMechId="10051" createdStamp="2024-02-06 12:10:09.721" createdTxStamp="2024-02-06 12:10:09.672" expireDate="04/2032" firstNameOnCard="Mark" lastNameOnCard="Tailor" lastUpdatedStamp="2024-02-06 12:10:09.721" lastUpdatedTxStamp="2024-02-06 12:10:09.672" paymentMethodId="10031" titleOnCard="Mr."/>

```
![image](https://github.com/G0V1NDK/Training-Assignment-Hotwax/assets/83280091/26a521c3-4ace-4661-b780-ff3106c1af5b)
