# Bake Ledger

A private business app for a home baking side business: what's in the pantry, what each dish costs to make, what sells, and what comes in from the online order page.

**Live app:** https://claude.ai/artifact/H4jWdQpYyTKWG5vsrd98LV (private, runs as a Claude artifact and installs as a desktop app)

## What it does

- **Dashboard:** sales, cost of goods, cash spent and profit by period, plus the most profitable dishes and what's running low.
- **Dishes:** each recipe with pan size, portions, ingredient weights, baker's percentages, method steps, cost per portion and margin, and a scale button for batch sizes.
- **Pantry:** what's on hand, pack prices (cost per 100 g, per ml or per item), low-stock alerts, restocking, and allergen tags for every ingredient.
- **Orders and expenses:** each sale with its locked-in ingredient cost. Logging an order can take the ingredients out of the pantry.
- **Price scout:** searches grocery store websites in Claude's built-in browser, then has Claude read off each product's size and price.
- **Storefront:** the menu, sizes and weekly limits shown on the public order page, plus pickup spots and hours, delivery, Spanish translations, and importing web orders.

## How it connects

```
Bake Ledger ──Export menu file──▶ storefront.json ──▶ bake-order (public order page on GitHub Pages)
     ▲                                                      │ customer orders
     └──────── Sync / Paste orders ◀── Google Sheet ◀── Apps Script (checks, saves, emails receipts)
```

The order page and the backend script live in a separate repository: [RaymondTecaxco/bake-order](https://github.com/RaymondTecaxco/bake-order).

## How it's built

- One file, `bake-ledger.html`: HTML, CSS and plain JavaScript, with no framework and no build step.
- Data (dishes, pantry, orders, settings) is saved in the artifact's own database in the owner's Claude account, not in this file. This repository holds code only: no customer data, recipes or keys.
- Claude artifact capabilities it uses: `db` (storage, readable and writable by the owner only), `mcp` (Claude's built-in browser, for the price scout and syncing orders), `sample` (Claude reads recipes, prices and translations), `downloads` (saving the menu file) and `desktop` (installing as an app).

## Making changes

1. Edit `bake-ledger.html`, then commit and push.
2. Publish the new version to the artifact through Claude. The installed app picks it up after it's reopened.
