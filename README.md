# DataWagon for MyBill

Resell DataWagon cloud VPS paid from your DataWagon account credit: automatic setup, power, reinstall, VNC console, reverse DNS and renewals.

This is the official DataWagon infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- DataWagon website: https://datawagon.com

## Server types

DataWagon supports VPS through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **DataWagon** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the DataWagon credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| VPS product group IDs | text | Yes |
| Payment method | text | No |
| API address | text | No |

- **VPS product group IDs** — DataWagon product group IDs that hold the VPS plans, separated by commas, like 11, 14. The ID is the number in the DataWagon order page address.
- **Payment method** — DataWagon gateway name for new orders. Leave empty to use your account default. Invoices are paid from your DataWagon credit either way.
- **API address** — Leave empty to use https://beta.api.datawagon.com/api.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-datawagon/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
