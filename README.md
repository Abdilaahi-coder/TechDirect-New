# TechDirect Mini

A responsive storefront for six desk and audio products. Open **index.html** in a browser to try it offline. The page uses plain HTML, CSS, JavaScript and inline SVG illustrations.

![TechDirect desktop collection](desktop.png)

[View the phone layout](mobile.png)

## Try the shopping flow

1. Select Audio and sort by lowest price. The Solo speaker appears first.
2. Add the $89 speaker and the $129 headphones. Open the bag to see a $218 subtotal.
3. Increase the speaker quantity to two. The subtotal becomes $307. Reduce it to zero to remove the speaker.

## Design choices

Search and category filters work together. Sorting changes the display order while the bag tracks products by ID. Quantities are capped at 99 per product. The browser stores quantities locally when storage is available. Browsers can restrict storage for locally opened files, in which case the bag still works during the session.

The catalogue uses fictional products and USD prices. This prototype covers browsing and cart interactions. It does not process payments or submit orders.
