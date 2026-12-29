---
name: marketplace
description: Browse SalesGency products (GTM engines, skills, templates, sessions, plans) and get a checkout link. Use when the user asks what SalesGency sells, what a product includes, what it costs, or wants to buy one.
---

# Marketplace

## Steps
1. Call `search_marketplace` with `query`, `category` or `type`. No account needed.
2. Call `get_marketplace_product` with the `id` for what it includes and requires.
3. Only when the user asks for the price or wants to buy, call `create_checkout_link` with `product_id`. Pass `customer_email` only if the user gave it for checkout.
4. Give the user the link. The Stripe page shows the live price. Creating a link charges nothing, and the user completes the payment themselves.

Do not quote a price from memory. `get_purchase_options` lists an older draft catalog, so use `create_checkout_link` for live pricing.
