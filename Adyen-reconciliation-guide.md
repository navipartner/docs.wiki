# Configuring reports in Adyen Customer Area

After NP Adyen Reconciliation is performed in Business Central, it is also necessary to configure reports in the **Adyen Customer Area**. This setup portion is internal, since our customers have no access to the Adyen portal.

## Report generation configuration

- Reconciliation involves receiving an .XLSX file with Adyen-prepared Settled or Externally Settled transactions.
- This report generation might be pre-configured in your **Adyen Customer Area** under the **Reports** section, and needs to have a specific set and order of columns that aligns with our documentation.

![automatic_report](https://github.com/user-attachments/assets/151df047-282b-46e6-8405-a79519cc1d35)

1. Navigate to the **Adyen Customer Area**.
2. Configure the automatic report generation by navigating to the **Reports** section and configuring the **Settlement details** and **External settlement detail (C)** reports.
3. Correctly set the report scheme column configuration.

![column_configuration](https://github.com/user-attachments/assets/ee8f5439-db0f-4b19-b1db-572fc0fcb9b7)

4. Make sure the **Settlement Detail Report** contains the following 27 fields in the exact order specified below:

 * Company Account
 * Merchant Account
 * Psp Reference
 * Merchant Reference
 * Payment Method
 * Creation Date
 * TimeZone
 * Type
 * Modification Reference
 * Gross Currency
 * Gross Debit (GC)
 * Gross Credit (GC)
 * Exchange Rate
 * Net Currency
 * Net Debit (NC)
 * Net Credit (NC)
 * Commission (NC)
 * Markup (NC)
 * Payment Method Variant
 * Modification Merchant Reference
 * Batch Number
 * DCC Markup (NC)
 * Surcharge Amount
 * Merchant Order Reference
 * Scheme Fees (NC)
 * Interchange (NC)
 * Payment Fees (NC)

5. Make sure the **External Settlement Detail (C) Report** contains the following 23 fields in the exact order specified below:

 * Company Account
 * Merchant Account
 * Psp Reference
 * Merchant Reference
 * Payment Method
 * Creation Date
 * TimeZone
 * Type
 * Modification Reference
 * Gross Currency
 * Gross Debit (GC)
 * Gross Credit (GC)
 * Exchange Rate
 * Net Currency
 * Net Debit (NC)
 * Net Credit (NC)
 * Commission (NC)
 * Markup (NC)
 * Payment Method Variant
 * Modification Merchant Reference
 * Merchant Order Reference
 * Scheme Fees (NC)
 * Interchange (NC)
