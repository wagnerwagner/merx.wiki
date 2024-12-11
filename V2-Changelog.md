**There a several breaking changes. It is not recommended to convert Merx 1 to Merx 2.**

*Merx 2 is dedicated to new projects.*

## Features

### Core
- Multi currency 
- More Classes
  - ListItem
  - ListItems
  - Price
  - Tax

### API
- Integrated API

### Panel
- Orders per Product
- Use Kirby’s new [Licences view](https://getkirby.com/releases/5/plugin-license)

## Breaking changes

- Remove formatPrice helper method. Use Merx::formatCurrency() instead.
- Product prices must have a currency.
- There is no more success page. Payments are handled by API (e.g. `https://example.com/api/shop/success`) `Merx::successUrl`
- `OrderPageAbstract` renamed to `Wagnerwagner\Merx\OrderPage`