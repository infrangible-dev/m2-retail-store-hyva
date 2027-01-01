# Infrangible Retail Store Hyvä

Makes the store search, the maps and the store pages of `infrangible/m2-retail-store` work in stores with a Hyvä
theme.

## How it works

- Hyvä uses the templates of this module instead of the ones of the base module (compatibility module fallback).
- "My Store": the store that the customer chose is shown in a line above the header.
- Inline scripts are registered with the Content Security Policy of Hyvä, so the module also works with the CSP
  version of the theme.
- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-retail-store`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-retail-store` 2.1

## Installation

```bash
composer require infrangible/m2-retail-store-hyva
bin/magento module:enable Infrangible_RetailStoreHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Retail Store Hyvä is licensed under the MIT License - see the LICENSE file for details.
