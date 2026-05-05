# Store AJAX API

Storefront JavaScript and AJAX endpoints exposed by Qumra. Use the `*Manager` helpers from `assets/main.js` / `assets/shop.js` rather than calling endpoints directly when possible — they keep the in-page state in sync and emit events.

> Prices in responses are in **minor units**. Render with `| money`, never divide by 100 yourself.

---

## Cart

### Endpoints

| Action | Method | Path |
|---|---|---|
| Get cart | `GET` | `/ajax/cart` |
| Add item | `POST` | `/ajax/cart/add` |
| Change qty | `POST` | `/ajax/cart/change` |
| Remove item | `POST` | `/ajax/cart/remove` |
| Clear cart | `POST` | `/ajax/cart/clear` |

### Response shape (every endpoint)

```json
{
  "success": true,
  "couponApplied": false,
  "couponDiscount": 0,
  "totalCompareAtPrice": 1470000,
  "totalPrice": 244500,
  "totalSavings": 1225500,
  "totalQuantity": 27,
  "items": [
    {
      "_id": "69729a063a0a43c10261b2a6",
      "productId": "696fa9251e3817d435c34b9d",
      "variantId": null,
      "quantity": 7,
      "price": 15500,
      "totalPrice": 108500,
      "compareAtPrice": 20000,
      "totalCompareAtPrice": 140000,
      "totalSavings": 31500,
      "productData": {
        "title": "Product name",
        "handle": "product-handle",
        "image": { "_id": "...", "fileUrl": "https://cdn.qumra.cloud/..." }
      }
    }
  ]
}
```

### Add

```js
await fetch('/ajax/cart/add', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    productId: 'product123',
    quantity: 2,
    variantId: 'variant456'   // optional
  })
});
```

### Change quantity

```js
await fetch('/ajax/cart/change', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ itemId: 'item123', quantity: 3 })
});
```

### Remove

```js
await fetch('/ajax/cart/remove', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ itemId: 'item123' })
});
```

### `CartManager` (preferred)

```js
await CartManager.add('productId', 1, 'variantId');
await CartManager.increment('itemId', currentQty);
await CartManager.decrement('itemId', currentQty);
await CartManager.update('itemId', 5);
await CartManager.remove('itemId');
await CartManager.clear();
```

### Templates patterns

```njk
<button onclick="CartManager.add('{{ product._id }}')">{{t('product.add_to_cart')}}</button>

<button onclick="CartManager.decrement('{{ item._id }}', {{ item.quantity }})">−</button>
<span data-item-qty="{{ item._id }}">{{ item.quantity }}</span>
<button onclick="CartManager.increment('{{ item._id }}', {{ item.quantity }})">+</button>

<button onclick="CartManager.remove('{{ item._id }}')">{{t('cart.remove_item')}}</button>

<span data-cart-count>{{ cart.totalQuantity }}</span>
<span data-cart-total>{{ cart.totalPrice | money }}</span>
```

### `cart:updated` event

```js
window.addEventListener('cart:updated', (e) => {
  // e.detail = full cart response
});
```

---

## Wishlist

### `WishlistManager`

```js
await WishlistManager.add('productId');
await WishlistManager.remove('productId');
await WishlistManager.toggle('productId');
await WishlistManager.clear();
```

### Event

```js
window.addEventListener('wishlist:updated', (e) => { /* e.detail */ });
```

### Template

```njk
<button onclick="WishlistManager.toggle('{{ product._id }}')"
        aria-label="{{t('product.wishlist')}}">
  ♥
</button>
```

---

## Search

### `SearchManager`

```js
const result = await SearchManager.search(query, { page: 1, limit: 20 });

// debounced suggestions for autocomplete
SearchManager.suggest(query, (results) => { /* ... */ }, 250 /* ms */);
```

---

## Product

### `ProductManager`

```js
const product = await ProductManager.get(productId);
const variant = await ProductManager.getVariant(productId, { color: 'red', size: 'M' });
```

Use these on the product page to react to option changes (color/size pickers updating price, image, stock, etc.).

---

## ID vs handle — recap

| Use | Field |
|---|---|
| URLs (`<a href>`, redirects) | `handle` (or `slug`) |
| AJAX / `*Manager.*(id, ...)` | `_id` |

Mixing them up is a common bug.

---

## `window.__QUMRA_CONFIG__`

The layout exposes these for client code:

```js
window.__QUMRA_CONFIG__ = {
  currency:       'SAR',
  currencySymbol: 'ر.س',
  language:       'ar',
  exchangeRate:   1,
  // theme can add its own keys (productsPerRow, animationsEnabled, messages: {...}, ...)
};
```

Keep additions backward-compatible — other widgets and `main.js` may read them.
