# Magento 2 Extension Price Lists

This Magento 2 Extension adds named price lists for B2B pricing. It is built for shops that manage contract prices, customer-specific price sets, wholesale tiers, or regional pricing and want to keep that logic inside Magento instead of spreadsheets.

Magento has several pricing tools, but B2B teams often need something more structured: a reusable price list with products, quantity tiers, customer assignments, priorities, and validity dates. Price Lists gives those agreements a clear place in Magento admin.

## What it is used for

- Create named price lists for B2B customers
- Assign price lists to customers or customer groups
- Match customers automatically by attributes and address data
- Store product prices and quantity tiers inside each price list
- Set validity dates for campaigns, contracts, and seasonal pricing
- Use website-specific price lists for different regions or brands
- Resolve conflicts when several price lists match one customer
- Provide customer account access to assigned price lists
- Support CSV and API-driven pricing workflows

## Typical Magento 2 use cases

- Contract price lists for negotiated B2B agreements
- Wholesale tiers such as Bronze, Silver, and Gold pricing
- Regional price lists for different markets
- VIP pricing for selected customers
- Seasonal campaign prices with start and end dates
- Customer group price lists for dealer or reseller programs
- Bulk price maintenance without editing products one by one

## Feature overview

Price Lists works as a pricing container. Each list can hold many product prices, quantity tiers, website settings, validity dates, and assignment rules. Merchants can manage price structures as business objects instead of spreading them across individual product records.

Customers can be assigned directly, through customer groups, or through matching conditions such as customer attributes and address data. When a customer matches more than one price list, priority and price selection settings decide which price is used.

## Screenshots

### Price list grid

![Magento 2 Price Lists admin grid](screenshots/pricelist-admin-grid.png)

Admins can review price lists with status, priority, and assignment information in one grid.

### Price list edit view

![Magento 2 Price List edit view](screenshots/pricelist-edit-view.png)

Each price list contains its products, assignment settings, validity dates, and pricing metadata.

### Product prices and quantity tiers

![Magento 2 Price List product prices and quantity tiers](screenshots/pricelist-product-tiers.png)

Product rows can include quantity tiers for volume pricing and negotiated contract prices.

### Customer assignment

![Magento 2 Price List customer assignment](screenshots/pricelist-customer-assignment.png)

Price lists can be assigned directly to selected customers when group-based rules are not specific enough.

### Customer group assignment

![Magento 2 Price List customer group assignment](screenshots/pricelist-group-assignment.png)

Customer group assignment keeps common wholesale or reseller price structures easy to maintain.

### Automatic customer matching

![Magento 2 Price List automatic customer matching](screenshots/pricelist-customer-conditions.png)

Matching rules can assign price lists based on customer attributes and address information.

### Website scope

![Magento 2 Price List website scope](screenshots/pricelist-website-scope.png)

Website scope helps separate price lists across regions, storefronts, brands, or currencies.

### Date ranges

![Magento 2 Price List date ranges](screenshots/pricelist-date-ranges.png)

Validity dates can be used for campaigns, contract periods, or planned price changes.

### Mass copy

![Magento 2 Price List mass copy](screenshots/pricelist-mass-copy.png)

Mass actions help duplicate price structures instead of rebuilding similar lists from scratch.

### Customer account price list access

![Magento 2 customer account price list access](screenshots/pricelist-my-prices.png)

Customers can review their assigned prices from the account area when the storefront workflow requires it.

## Installation

This is a commercial Magento 2 Extension. The source code is not published in this repository.

Customers receive access through SoftwareSilo after purchase. Installation and update instructions are available in the customer account and in the documentation.

## Documentation

- Product page: https://softwaresilo.io/en/magento2-extension-pricelists
- Documentation: https://kb.softwaresilo.io/pricelist
- Support: https://softwaresilo.io/en/contact

## License

Commercial license. This repository is an information page only and does not grant usage rights for the extension.
