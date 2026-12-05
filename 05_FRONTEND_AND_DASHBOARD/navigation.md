# Navigation

## Primary navigation
Sidebar sections (VERIFIED): main (dashboard/profile), financial/inventory (warehouses/purchases/sales/returns), people/admin (customers/suppliers/employees), general accounts (treasury/expenses/accounting), system (settings).

## Secondary navigation
Per-module hub nav include files provide sub-page links (e.g., sales_hub_nav, purchases_hub_nav, etc.).

## Access behavior
Unauthorized links are rendered disabled with `aria-disabled` and JS alert via `nav_disabled()`.
