# Changelog

## 2.1.0

### Added

- Shows the store that the customer chose ("My Store" of `infrangible/m2-retail-store` 2.1) in a line above the header.

### Changed

- Requires `infrangible/m2-retail-store` 2.1.

## 2.0.0

### Breaking changes

- Requires Magento 2.4.6 or newer, PHP 8.1 or newer and Hyvä Theme 1.3.11 or newer. Use version 1.x for older
  versions.
- Requires `infrangible/m2-retail-store` 2.0.
- The class `Plugin\RetailStore\Block\Widget\GoogleMaps\Search\Buttons` is removed.
- Requires `infrangible/m2-google-maps-hyva` 2.0.

### Changed

- The button template replaces the one of the base module through the compatibility module fallback of Hyvä instead of a
  plugin, which also changed stores with other themes.
- The texts of the search buttons are available to screen readers on small screens.

### Added

- The store search works with a strict Content Security Policy.
