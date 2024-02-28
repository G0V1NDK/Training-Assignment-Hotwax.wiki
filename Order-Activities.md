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
<Party partyId="10022" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/>
<!--Person-->
<Person firstName="Mark" lastName="Tailor" oldMaritalStatus="Y" partyId="10022"/>
<!--Party Role-->
<PartyRole partyId="10022" roleTypeId="CUSTOMER"/>
<!--User Login-->
<UserLogin currentPassword="$SHA$l4/hiSRX0lXWBJ$lsZCGf_cdl6s-XRvFoWkHRJsP_M" enabled="Y" partyId="10022" requirePasswordChange="N" successiveFailedLogins="1" userLoginId="jhon12"/>
<!--Contact mech-->
<ContactMech contactMechId="10041" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10042" contactMechTypeId="TELECOM_NUMBER"/>
<!--Postal Address-->
<PostalAddress address1="HotWax Media Inc." address2="136 S MAIN ST #A200" city="Salt Lake City" contactMechId="10041" countryGeoId="USA" postalCode="84101" stateProvinceGeoId="AA"/>
<!--Telecom Number-->
<TelecomNumber areaCode="736" contactMechId="10042" contactNumber="4080" countryCode="877"/>
<!--Party Contact Mech-->
<PartyContactMech contactMechId="10041" fromDate="2024-02-05 10:49:17.265" partyId="10022"/>
<PartyContactMech contactMechId="10042" fromDate="2024-02-05 10:48:54.481" partyId="10022"/>
<!--Party Contact Mech Purpose-->
<PartyContactMechPurpose contactMechId="10041" contactMechPurposeTypeId="BILLING_LOCATION" fromDate="2024-02-05 10:49:17.235" partyId="10022"/>
<PartyContactMechPurpose contactMechId="10041" contactMechPurposeTypeId="SHIPPING_LOCATION" fromDate="2024-01-23 10:33:06.71" partyId="10022"/>
<!--Order Header-->
<OrderHeader createdBy="jhon12" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1000" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_CREATED"/>
<!--Order Role-->
<OrderRole orderId="HWMDEMO1000" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/>
<!--Order Item-->
<OrderItem orderId="HWMDEMO1000" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_CREATED" unitPrice="920.000"/>
<OrderItem orderId="HWMDEMO1000" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_CREATED" unitPrice="920.000"/>
<!--Order Contact Mech-->
<OrderContactMech contactMechId="10041" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1000"/>
<OrderContactMech contactMechId="10042" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1000"/>
<!--Order Item Ship Group-->
<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" isGift="N" orderId="HWMDEMO1000" shipGroupSeqId="00001" shipmentMethodTypeId="GROUND"/>
<!--Order Item Ship Group Assoc-->
<OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00001"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00001"/>
<!--Payment Method-->
<PaymentMethod fromDate="2024-02-05 10:53:14.242" partyId="10022" paymentMethodId="10021" paymentMethodTypeId="CREDIT_CARD"/>
<!--Credit Card-->
<CreditCard cardNumber="4111111111111111" cardType="CCT_VISA" contactMechId="10040" expireDate="02/2028" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="10021" titleOnCard="Mr."/>
<!--Order Payment Preference-->
<OrderPaymentPreference orderId="HWMDEMO1000" orderPaymentPreferenceId="pay1000" paymentMethodId="10021" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_SETTLED"/>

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

<!-- Party -->
<Party partyId="10022" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED"/>

<!-- Person -->
<Person firstName="Mark" lastName="Tailor" oldMaritalStatus="Y" partyId="10022"/>

<!-- Order header -->
<OrderHeader createdBy="jhon12" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1001" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_APPROVED"/>

<!-- Order Role -->
<OrderRole orderId="HWMDEMO1001" partyId="10022" roleTypeId="CUSTOMER"/>

<!-- Order Item -->
<OrderItem orderId="HWMDEMO1001" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_APPROVED" unitPrice="920.000"/>
<OrderItem orderId="HWMDEMO1001" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_APPROVED" unitPrice="920.000"/>

<!-- Order Item Ship Group -->
<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="10040" createdStamp="2024-02-05 18:00:17.0" isGift="N" lastUpdatedStamp="2024-02-05 18:33:43.782" maySplit="N" orderId="HWMDEMO1001" shipGroupSeqId="00002" shipmentMethodTypeId="GROUND"/>

<!-- Order Item Ship Group Assoc -->
<OrderItemShipGroupAssoc orderId="HWMDEMO1001" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00002"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1001" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00002"/>

<!--Payment Method-->
<PaymentMethod fromDate="2024-02-05 10:53:14.242" partyId="10022" paymentMethodId="10030" paymentMethodTypeId="CREDIT_CARD"/>

<!-- Credit Card -->
<CreditCard cardNumber="6011111111111117" cardType="CCT_DISCOVER" contactMechId="10040" expireDate="04/2027" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="10030" titleOnCard="Mr."/>

<!-- Order Payment Preference -->
<OrderPaymentPreference orderId="HWMDEMO1001" orderPaymentPreferenceId="pay1001" paymentMethodId="10030" paymentMethodTypeId="CREDIT_CARD"  statusId="PAYMENT_SETTLED"/>

<!-- Order Contact Mech -->
<OrderContactMech contactMechId="10041" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1001"/> 
<OrderContactMech contactMechId="10042" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1001"/>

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
<OrderHeader createdBy="jhon12" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1002" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_CANCELLED"/>

<!-- Order Role -->
<OrderRole orderId="HWMDEMO1002" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/>

<!-- Order Item -->
    <!-- Item-1 -->
    <OrderItem orderId="HWMDEMO1002" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_CANCELLED" unitPrice="920.000"/>
    <!-- Item - 2 -->
    <OrderItem orderId="HWMDEMO1002" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_CANCELLED" unitPrice="920.000"/>

<!-- Order Item Ship Group -->
<OrderItemShipGroup carrierPartyId="FEDEX" carrierRoleTypeId="CARRIER" contactMechId="10040" isGift="N" maySplit="N" orderId="HWMDEMO1002" shipGroupSeqId="00003" shipmentMethodTypeId="GROUND"/>

<!-- Order Item Ship Group Assoc -->
<OrderItemShipGroupAssoc orderId="HWMDEMO1002" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00003"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1002" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00003"/>

<!-- Order Contact Mech -->
<OrderContactMech contactMechId="10041" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1000"/> 
<OrderContactMech contactMechId="10042" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1000"/>

<!-- Payment Method -->
<PaymentMethod fromDate="2024-02-06 00:00:00.0" partyId="10022" paymentMethodId="cash102" paymentMethodTypeId="CASH"/>

<!-- Order Payment Preference -->
<OrderPaymentPreference orderId="HWMDEMO1002" orderItemSeqId="101" orderPaymentPreferenceId="pay1003" paymentMethodId="cash102" paymentMethodTypeId="CASH" shipGroupSeqId="00003" statusId="PAYMENT_NOT_RECEIVED"/>
<OrderPaymentPreference orderId="HWMDEMO1002" orderItemSeqId="102" orderPaymentPreferenceId="pay1003" paymentMethodId="cash102" paymentMethodTypeId="CASH" shipGroupSeqId="00003" statusId="PAYMENT_NOT_RECEIVED"/> 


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

<!-- Contact Mech -->
<ContactMech contactMechId="10051" contactMechTypeId="POSTAL_ADDRESS"/>
<ContactMech contactMechId="10052" contactMechTypeId="TELECOM_NUMBER"/>

<!-- Postal Address -->
<PostalAddress address1="HotWax Media Inc." address2="307 W 200 S Suite 4003" city="Salt Lake City" contactMechId="10051" countryGeoId="USA" postalCode="84101" stateProvinceGeoId="UT"/>

<!-- TelecomNumber -->
<TelecomNumber areaCode="405" contactMechId="10052" contactNumber="2667" countryCode="888"/>

<!--Order header  -->
<OrderHeader createdBy="jhon12" currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderDate="2024-02-05 00:00:00.0" orderId="HWMDEMO1003" orderTypeId="SALES_ORDER" productStoreId="9000" statusId="ORDER_COMPLETED"/>

<!-- Order Role -->
<OrderRole orderId="HWMDEMO1003" partyId="10022" roleTypeId="BILL_TO_CUSTOMER"/>

<!-- Order Item -->
    <!-- Item-1 -->
    <OrderItem orderId="HWMDEMO1003" orderItemSeqId="101" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="10013" quantity="2.000000" statusId="ITEM_COMPLETED" unitPrice="920.000"/>
    <!-- Item - 2 -->
    <OrderItem orderId="HWMDEMO1003" orderItemSeqId="102" orderItemTypeId="PRODUCT_ORDER_ITEM" prodCatalogId="10000" productCategoryId="ID101" productId="iph101" quantity="2.000000" statusId="ITEM_COMPLETED" unitPrice="920.000"/>

<!-- Order Item Ship Group -->
<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="10051" isGift="N" maySplit="N" orderId="HWMDEMO1003" shipGroupSeqId="00004" shipmentMethodTypeId="GROUND"/>

<!-- Order Item Ship Group Assoc -->
    <!--item-1-->
    <OrderItemShipGroupAssoc orderId="HWMDEMO1003" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00004"/>
    <!--item-2-->
    <OrderItemShipGroupAssoc orderId="HWMDEMO1003" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00004"/>

<!-- Payment Method -->
<PaymentMethod fromDate="2024-02-05 10:53:14.242" partyId="10022" paymentMethodId="10031" paymentMethodTypeId="CREDIT_CARD"/>

<!-- credit Card -->
<CreditCard cardNumber="378282246310005" cardType="CCT_AMERICANEXPRESS" contactMechId="10051" expireDate="04/2032" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="10031" titleOnCard="Mr."/>

<!-- Order Payment Preference -->
<OrderPaymentPreference orderId="HWMDEMO1003" orderItemSeqId="101" orderPaymentPreferenceId="pay1004" paymentMethodId="10031" paymentMethodTypeId="CREDIT_CARD" shipGroupSeqId="00004" statusId="PAYMENT_SETTLED"/>

<!-- order contact mech -->
<OrderContactMech contactMechId="10051" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1002"/> 
<OrderContactMech contactMechId="10052" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1002"/>

<!--shipment-->
<Shipment primaryOrderId="HWMDEMO1003" primaryShipGroupSeqId="00004" shipmentId="HwmDemo1000" shipmentTypeId="SALES_SHIPMENT" statusId="SHIPMENT_SHIPPED"/>

<!-- Shipment Item -->
<ShipmentItem shipmentId="HwmDemo1000" shipmentItemSeqId="S_ITEM_01" productId="10013" quantity="2.000000"  />
<ShipmentItem shipmentId="HwmDemo1000" shipmentItemSeqId="S_ITEM_02" productId="iph101" quantity="2.000000"  />

<!-- Shipment Contact Mech -->
<ShipmentContactMech shipmentId ="HwmDemo1000" ShipmentContactMechTypeId="SHIP_TO_ADDRESS" contactMechId="10051" />

<!--order shipment-->
<OrderShipment orderId="HWMDEMO1003" orderItemSeqId="101" quantity="2.000000" shipGroupSeqId="00004" shipmentId="HwmDemo1000" shipmentItemSeqId="si101"/> 
<OrderShipment orderId="HWMDEMO1003" orderItemSeqId="102" quantity="2.000000" shipGroupSeqId="00004" shipmentId="HwmDemo1000" shipmentItemSeqId="si101"/> 

```
![image](https://github.com/G0V1NDK/Training-Assignment-Hotwax/assets/83280091/26a521c3-4ace-4661-b780-ff3106c1af5b)
