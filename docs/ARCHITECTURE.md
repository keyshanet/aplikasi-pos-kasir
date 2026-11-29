# T-POS Architecture

## Application boundaries

- Laravel REST API provides authentication, authorization, transactions, inventory, reporting, and tenant isolation.
- PostgreSQL is the system of record.
- Redis is optional for cache and queue processing.
- Flutter provides POS and mobile/web cash register access.
- Laravel or a separate web frontend provides Owner and Super Admin panels.

## API

All endpoints use `/api/v1`.

## Tenant isolation

The authenticated user's tenant membership is the authority for tenant scope. A `tenant_id` supplied by a client must never grant authorization.

## Roles

- Super Admin
- Owner
- Manager
- Cashier

## Core transaction rule

Sales calculate prices, discounts, tax, payment totals, and stock changes on the backend inside one database transaction. Stocks use locking and stock movements are mandatory audit records.
