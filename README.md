# KBRS Configurator

Customer configurator for custom KBRS products. It's built and tested as a standalone web page first, then moved into a Shopify app once it works the way we want.

## Current status

**Prototype v0.2: ShowerSlope (custom pans only)**

- Step 1: choose the drain (ShowerSlope Point Drain or ShowerSlope Linear Drain)
- Step 2: choose the shape (Square / Rectangle works; Neo-angle and Custom shape come in a later build)
- Step 3: rectangle size, by dragging handles or typing sizes down to 1/32"
- Step 4: drain details. Point: grate and location. Linear: type, wall, length, distance from wall, position along the wall
- Step 5: optional curb (type and sides)
- Step 6: review with drawing, summary, job name, notes, and the list of specs that will go with the order

## How we build

- One product at a time, one step at a time. Each step is approved before the next one starts.
- Every screen must work on phones as well as desktop.
- Standard pans have a fixed drain and are sold as regular products, so this configurator is for custom pans only.
- Product rules (sizes, limits, options) live in one place: the `RULES` block at the top of the script in `index.html`. Values marked PLACEHOLDER still need KBRS numbers.

## Running it

`index.html` is a single self-contained page. Open it in a browser; nothing needs to be installed.

## Sharing a public link later (GitHub Pages)

GitHub Pages is **off** right now, so nothing is public. To share the configurator with a plain web address later:

1. On GitHub, open this repo and go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Pick the branch **main** and the folder **/ (root)**, then click **Save**.
4. After a minute or two the page goes live at **https://kbrs-dev.github.io/configurator/**. It updates on its own whenever `main` changes.

Anyone with that link can open the page. To make it private again, go back to **Settings → Pages** and click **Unpublish site**. GitHub Pages on a private repo may need a paid GitHub plan.
