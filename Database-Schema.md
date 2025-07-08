# Database Schema

The authoritative schema lives in docs/database-schema.md.

Quick ERD:

```
accounts 1-* transactions *-1 categories
```

Key tables:

* **accounts** – Cash & Card accounts.
* **categories** – Income & Expense groups.
* **transactions** – All monetary events.
* **debts** – Borrowed / lent records. 