# RDBMS
- This Week 01 requirements analysis task specifies a relational database for MediCare Pharmacy to replace manual spreadsheets and unlinked billing software with centralized stock, batch, billing, supplier, customer, staff, return, and audit tracking.

- It excludes online ordering, home delivery, insurance claims, accounting ledgers, and payroll, while modeling store operations around ~2,500 products, ~4,000 batches, ~150 daily bills, two peak billing terminals, and INR pricing with GST.

- Key functional and non-functional requirements cover earliest-expiry batch selection, split payments, prescription checks for restricted drugs, audit logging, transaction integrity, concurrency control, backups, and five management reports.

- Core business rules enforce stock and expiry limits, manager approvals for price edits or discounts above 10%, 7-day sealed non-refrigerated return limits, non-editable completed bills, and individual staff logins.

- It defines 11 candidate entities (PRODUCT, CATEGORY, BATCH, SUPPLIER, CUSTOMER, EMPLOYEE, SALES_ORDER, ORDER_ITEM, PAYMENT, PURCHASE_RECEIPT, and AUDIT_LOG) to carry forward into Week 2 ER modeling.
