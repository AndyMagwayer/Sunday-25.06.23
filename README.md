# Sunday-25.06.23

Open [index.html](index.html) for the standalone CSS demo.

## Separate cart styling from cart behavior

The offer cards in [index.html](index.html) use a `div.cart-btn`, and the four product tiles use `span.product_add_cart`. These controls are visual mockups, not native buttons, and there is no script on the page updating a cart. For a real storefront, replace the decorative controls with accessible actions and test quantity and cart state independently from the hover treatment in [main.css](main.css).
