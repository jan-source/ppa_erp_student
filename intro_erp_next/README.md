
## Procurement Data Model

The procurement flow links purchase orders and purchase receipts through their respective item tables. The `parent` field connects an item to its document, while `purchase_order` connects a receipt item back to the originating order. Apart from the displayed primary and foreign keys, the columns shown in the diagram are examples rather than complete table schemas.

![ERPNext procurement table relationships](procurement_flow_diagram.svg)

## Sample Queries Procurement 

### Get Purchase Orders

```sql
Select name, 
    supplier, 
    schedule_date,                 
    total_qty, 
    transaction_date, 
    set_warehouse
FROM `tabPurchase Order`
```

### Get Purchase Order Items
```sql 
Select 
    name, 
    parent, 
    item_name, 
    schedule_date,
    rate,         
    qty, 
    warehouse                                    
FROM `tabPurchase Order Item`
```

### Joinining Purchase Orders and Purchase Order Items
```sql
SELECT
    po.name, 
    po.supplier,            
    po.total_qty, 
    po.transaction_date, 
    po.set_warehouse,
    po_items.item_name, 
    po_items.schedule_date,
    po_items.rate,         
    po_items.qty, 
    po_items.warehouse 
FROM `tabPurchase Order` po
LEFT JOIN `tabPurchase Order Item` po_items  
ON po.name = po_items.parent;
```

### Get Purchase Receipts
```sql
SELECT
    name, 
    posting_date 
FROM `tabPurchase Receipt`
```

### Get Purchase Receipt Items
```sql
SELECT 
    name, 
    parent
FROM `tabPurchase Receipt Item`
```



### Test a specific Purchase Order
**Example: PUR-ORD-2026-09-01422**

1. First get data on Purchase Oder
```sql
SELECT 
    name,
    supplier,
    transaction_date,
    schedule_date as required_by
FROM `tabPurchase Order`
WHERE name="PUR-ORD-2026-09-01422"
;
```

2. Get Data on Purchase Order Item
```sql
SELECT 
    name,
    parent,
    qty,
    warehouse,
    schedule_date
FROM `tabPurchase Order Item`
WHERE parent="PUR-ORD-2026-09-01422"
;
```

3. Purchase Order Receipt Item
```sql
SELECT 
    name,
    parent,
    purchase_order   
FROM `tabPurchase Receipt Item`
WHERE purchase_order="PUR-ORD-2026-09-01422"
;
```


4. Purchase Order Receipt
```sql
SELECT 
    name,    
    supplier,
    total_qty,
    posting_date
FROM `tabPurchase Receipt`
WHERE name="MAT-PRE-2026-01421"
;
```


### Join information from all four tables
```sql
SELECT
    po.name, 
    po.supplier,            
    po.total_qty, 
    po.transaction_date, 
    po.set_warehouse,
    po_items.item_name, 
    po_items.schedule_date,
    po_items.rate,         
    po_items.qty, 
    po_items.warehouse,
    po_receipt_item.parent as receipt_item_parent,
    po_receipt.posting_date as delivered_date
FROM `tabPurchase Order` po
LEFT JOIN `tabPurchase Order Item` po_items  
	ON po.name = po_items.parent
LEFT JOIN `tabPurchase Receipt Item` po_receipt_item
	ON po.name = po_receipt_item.purchase_order
LEFT JOIN `tabPurchase Receipt` po_receipt
	ON po_receipt_item.parent =  po_receipt.name 
;
```
