# KBRS Configurator

Customer configurator for custom KBRS products. It's built and tested as a standalone web page first, then moved into a Shopify app once it works the way we want.

## Current status

**Prototype v0.1: ShowerSlope (custom pans only)**

- Step 1: choose the drain (ShowerSlope Point Drain or ShowerSlope Linear Drain)
- Step 2: choose the shape (Square / Rectangle works; Neo-angle and Custom shape come in a later build)
- Step 3: rectangle size, by dragging handles or typing sizes down to 1/32"
- Drain location and Review come next

## How we build

- One product at a time, one step at a time. Each step is approved before the next one starts.
- Every screen must work on phones as well as desktop.
- Standard pans have a fixed drain and are sold as regular products, so this configurator is for custom pans only.
- Product rules (sizes, limits, options) live in one place: the `RULES` block at the top of the script in `index.html`. Values marked PLACEHOLDER still need KBRS numbers.

## Running it

`index.html` is a single self-contained page. Open it in a browser; nothing needs to be installed.
