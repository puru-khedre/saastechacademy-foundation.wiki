# Activity 1

Create new order

```text
Order Id: HWMDEMO1000
Order Status: Created
Order Items: any two products from catalog.
Order Items Status: Created
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: UPS Ground
Billing Method: Credit Card - Visa 4111 1111 1111 1111
Billing Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080
```

1. Creating order

   ```xml
   <entity-engine-xml>
      <OrderHeader orderId="HWMDEMO1000" orderTypeId="SALES_ORDER" statusId="ORDER_CREATED" createdBy="mark-tailor" orderDate="2024-02-03 00:00:00.0" entryDate="2024-02-04 00:00:00.0" />
   </entity-engine-xml>
   ```

   ![alt text](https://github.com/puru-khedre/saastechacademy-foundation/assets/101047627/d96821ec-47b4-4f5e-8400-c8daee2fd8b1)

2. Creating order status

   ```xml
   <entity-engine-xml>
      <OrderStatus orderStatusId="HWMDEMO1000CREATED" orderId="HWMDEMO1000" statusId="ORDER_CREATED" statusUserLogin="mark-tailor" />
   </entity-engine-xml>
   ```

   ![alt text](https://github.com/puru-khedre/saastechacademy-foundation/assets/101047627/7c830ebf-1187-47a3-9712-de6b5e2f64e4)

3. Adding order items

   ```xml
   <entity-engine-xml>
      <OrderItem orderId="HWMDEMO1000" orderItemSeqId="1" productId="PURU_VARIANT_PROD1" statusId="ITEM_CREATED" quantity="23"/>
      <OrderStatus orderStatusId="HWMDEMO10001CREATED" orderId="HWMDEMO1000" orderItemSeqId="1" statusId="ITEM_CREATED" />
      <OrderItem orderId="HWMDEMO1000" orderItemSeqId="2" productId="PURU_VARIANT_PROD2" statusId="ITEM_CREATED" quantity="3"/>
      <OrderStatus orderStatusId="HWMDEMO10002CREATED" orderId="HWMDEMO1000" orderItemSeqId="2" statusId="ITEM_CREATED" />
    </entity-engine-xml>
   ```

   ![alt text](https://github.com/puru-khedre/saastechacademy-foundation/assets/101047627/eea49640-9d08-44c4-9665-ef21efb6cf21)

4. Adding billing and shipping location

   ```xml
   <entity-engine-xml>
      <OrderContactMech orderId="HWMDEMO1000" contactMechId="10022" contactMechPurposeTypeId="BILLING_LOCATION"/>
      <OrderContactMech orderId="HWMDEMO1000" contactMechId="10022" contactMechPurposeTypeId="SHIPPING_LOCATION"/>
   </entity-engine-xml>
   ```

5. Adding order roles for bill and ship to customer

   ```xml
   <entity-engine-xml>
        <OrderRole orderId="HWMDEMO1000" roleTypeId="SHIP_TO_CUSTOMER" partyId="MarkCustomer"/>
        <OrderRole orderId="HWMDEMO1000" roleTypeId="BILL_TO_CUSTOMER" partyId="MarkCustomer"/>
   </entity-engine-xml>
   ```

6. Adding other contact mechanism

   ```xml
   <entity-engine-xml>
        <OrderContactMech orderId="HWMDEMO1000" contactMechId="10024" contactMechPurposeTypeId="PHONE_BILLING"/>
        <OrderContactMech orderId="HWMDEMO1000" contactMechId="10024" contactMechPurposeTypeId="PHONE_SHIPPING"/>
        <OrderContactMech orderId="HWMDEMO1000" contactMechId="10023" contactMechPurposeTypeId="PRIMARY_EMAIL"/>
   </entity-engine-xml>
   ```

   ![alt text](https://github.com/puru-khedre/saastechacademy-foundation/assets/101047627/62ac6de8-11e8-45c2-80f7-3a0d68a7bf95)

7. Creating ship groups and association with order items

   ```xml
   <entity-engine-xml>
      <OrderItemShipGroup orderId="HWMDEMO1000" shipGroupSeqId="1" shipmentMethodTypeId="GROUND" carrierPartyId="UPS" />
      <OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="1" shipGroupSeqId="1" quantity="23"/>
      <OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="2" shipGroupSeqId="1" quantity="3"/>
   </entity-engine-xml>
   ```

   ![alt text](https://github.com/puru-khedre/saastechacademy-foundation/assets/101047627/1cdb737c-e306-42b6-95d4-6fa6f9827b3b)

8. Adding payment method

   ```xml
   <entity-engine-xml>
      <OrderPaymentPreference orderPaymentPreferenceId="PKPAYPREF1000" orderId="HWMDEMO1000" paymentMethodTypeId="CREDIT_CARD" paymentMethodId="10010" statusId="PAYMENT_AUTHORIZED" />
   </entity-engine-xml>
   ```

   ![alt text](https://github.com/puru-khedre/saastechacademy-foundation/assets/101047627/3bc98cbe-903d-4ce4-ab62-3fbc072795f2)
