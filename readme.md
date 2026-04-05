# 🛍️ Shopify Featured Products + Infinite Scroll

## 📌 Overview

Custom Shopify collection implementation that:

* Displays **featured products first**
* Loads products in **batches of 20**
* Uses **automatic infinite scroll (no button click)**
* Provides a smooth and seamless browsing experience

---

## ⚙️ Implementation

### 1. Product Loading

```liquid
{% assign products_per_page = collection.products_count %}
{% paginate collection.products by products_per_page %}
```

👉 Loads all products into the page for full control via JavaScript

---

### 2. Featured Product Priority

```liquid
{% for product in collection.products %}
  {% if product.tags contains 'featured' %}
    <!-- Featured product -->
  {% endif %}
{% endfor %}

{% for product in collection.products %}
  {% unless product.tags contains 'featured' %}
    <!-- Normal product -->
  {% endunless %}
{% endfor %}
```

👉 Ensures featured products always appear at the top

---

### 3. Infinite Scroll (JavaScript)

```javascript
let visibleCount = 20;

function loadMore() {
  visibleCount += 20;
}
```

* Initially shows 20 products
* Loads next 20 on scroll
* Continues until all products are visible

---

### 4. Auto Scroll Trigger

```javascript
const observer = new IntersectionObserver((entries) => {
  if (entries[0].isIntersecting) {
    loadMore();
  }
});
```

👉 Automatically loads more products as user scrolls

---

## 🚀 Features

* ✅ Featured-first sorting
* ✅ Infinite scroll (auto load)
* ✅ No page reload
* ✅ Smooth user experience
* ✅ Easy to integrate into any Shopify theme

---

## 🏁 Result

✔ Featured products displayed first
✔ Progressive loading (20 at a time)
✔ Seamless infinite scrolling experience

---
