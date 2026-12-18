# Mage2Expert Recent Sales Notification – Hyvä Compatibility

Makes [Mage2Expert Recent Sales Notification](https://magentoexpert.co.in/extensions/recent-sales.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: real and fake orders, names, places, products, timing,
positions, animations, layouts, templates, REST/GraphQL and admin settings. On Hyvä the base module's popup
script needs RequireJS and jQuery, which Hyvä does not load, so no popup is shown. This module replaces that
one script with plain JavaScript and adds the popup styles to your Hyvä Tailwind build.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Recent Sales Notification](https://magentoexpert.co.in/extensions/recent-sales.html) (`mage2expert/module-recent-sales`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-recent-sales
bin/magento setup:upgrade
bin/magento hyva:config:generate
cd app/design/frontend/<Vendor>/<theme>/web/tailwind && npm run build
bin/magento cache:flush
```

## What it supports on Hyvä

- The popup on every page (not on the checkout), loaded after the page loads, with the same popup text
  placeholders and product link
- Positions, slide/fade/zoom animations, first delay, frequency, display duration, loop, pause on hover
- Close button (stays closed for the browser session), "Show on Mobile", "Show Time"
- Background color, background image and template layouts with text and icon colors
- Works under Hyvä's strict Content Security Policy (the inline script is registered with Hyvä CSP)

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
