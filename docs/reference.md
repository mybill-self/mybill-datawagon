# DataWagon integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `datawagon`
- Class: `Modules\Providers\Datawagon\DatawagonProvider`
- Installed path: `modules/providers/datawagon/DatawagonProvider.php`

## Settings

- `api_key` (password), required — API Key
- `product_groups` (text), required — VPS product group IDs. DataWagon product group IDs that hold the VPS plans, separated by commas, like 11, 14. The ID is the number in the DataWagon order page address.
- `payment_method` (text) — Payment method. DataWagon gateway name for new orders. Leave empty to use your account default. Invoices are paid from your DataWagon credit either way.
- `api_url` (text) — API address. Leave empty to use https://beta.api.datawagon.com/api.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
