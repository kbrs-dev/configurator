# KBRS Configurator

Customer configurator for custom KBRS products. It's built and tested as a standalone web page first, then moved into a Shopify app once it works the way we want.

## Current status

**Prototype v0.4: ShowerSlope (custom pans only)**

- Step 1: choose the drain (ShowerSlope Point Drain or ShowerSlope Linear Drain)
- Step 2: shape and size together. Drag the sides of the drawing (they highlight as you drag) or type sizes; Rotate view turns the drawing a quarter turn. Square / Rectangle (width, depth, keep square); Neo-angle (angled corner at front left or right; customer enters width, depth and both straight walls, with "keep the angle at 45°" on by default; the angled side and its angle are worked out); Custom shape (drag sides or corners, add or remove corners, L-shape and notch presets, exact corner positions)
- Step 3: drain details. Point: drain model (KBRS Oatey Drain, FloFx Round, FloFx Square), grate, one or two drains (two drains slope to a ridge halfway between them), drain location (D1/D2, D3/D4), Perimeter Flat Spot (one width, or each side F1, F2… set or dragged), seats and benches from the KBRS catalog (S1, S2…: corner seats 18″/23″/10″ ladies leg ledge as a diagonal flat spot in any square corner; 30–48″ × 14″ benches on any side, draggable along the wall, ; every seat and bench gets a red-orange measurement row outside a wall, started by its S bubble), optional thicker pan. Linear: type, wall, length, distance from wall, position along the wall, optional flat areas
- Step 4: shipping. Optional shipping cut (suggested for large pans); pans too big for the machine are split automatically
- Step 5: review with drawing, summary, job name, notes, and the list of specs that will go with the order

- **View order form:** a live order form with the drawing, customer notes, and an internal CAD/production section (T2 run, thickness, slope rise, zero plane, cut depths, blank size, pieces)

## How we build

- One product at a time, one step at a time. Each step is approved before the next one starts.
- Every screen must work on phones as well as desktop.
- ShowerSlope pans do not get curbs.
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
