# Batch42 Bakery

A single-page ordering site for **Batch42 Bakery**, a home bakery in the Vaal, South Africa. Customers can browse South African bakes, check ingredients and allergens, request dietary swaps, build a custom bake, and send an order for collection or delivery with EFT payment.

**Live demo:** [https://batch42-bakery.onrender.com/](https://batch42-bakery.onrender.com/)

## Overview

The app is a client-side bakery storefront. Every bake is made to order. The menu lists the standard recipe for each item, tracks gluten, dairy, egg, soy and nuts, and lets the customer request ingredient swaps. Orders, proof of payment and customer-service feedback are sent from the browser by email.

The interface has four pages:

- **Home** — introduction, dietary shortcuts, catering booking, and a star rating for customer service
- **Menu** — searchable, filterable catalogue of ten bakes
- **Build Your Own** — custom bake with dietary needs, swaps, toppings and quantity
- **Order & Pay** — cart, collection or delivery, customer details, EFT instructions and order submission

## Key features

- **Itemised menu** with ingredients, allergen tags, dietary “Meets” labels, and a nut-exposure note on every bake
- **Search and dietary filters** for vegan, lactose, nut ingredients, gluten-free, egg-free and soy-free. Filters keep bakes that already meet the need or can meet it with listed swaps, and apply those swaps automatically
- **Ingredient swaps** such as gluten-free flour, plant-based dairy, flax egg, soy-free dark chocolate and certified gluten-free oats, plus a “Make this vegan” shortcut
- **Build Your Own** flow: choose a base bake, set dietary needs, review swaps, pick toppings that do not conflict with those needs, set quantity, and add the bake to the order
- **Order cart** with bake references (`BATCH42-xxx-01`), quantity controls, and a fixed local delivery fee of R40
- **Collection or delivery**, including suburb, street address, and optional browser location sharing
- **Catering bookings** with event date, number of people or units, and event details
- **EFT payment** with bank details, a generated order reference, and a mailto link for proof of payment
- **Order submission** by email or by copying the order summary, with validation for an empty cart, name, contact number and delivery address
- **Home-kitchen allergy warning** so customers can list allergies for the bakery to confirm before baking
- **Prices shown as “Price on request”** while menu prices remain unset in the page data

Menu items include buttermilk scones, banana and cinnamon muffins, jam tarts, malva pudding, oat and raisin cookies, dark chocolate brownies, vanilla layer cake, pannekoek, koeksisters and buttermilk rusks.

## Tech stack

- HTML5
- CSS3 (custom properties, Flexbox, Grid, sticky layout, responsive breakpoints)
- Vanilla JavaScript
- Google Fonts (Fraunces and Karla)
- Browser APIs: `mailto`, Clipboard, and Geolocation

There is no build step, framework, backend or database. Cart contents live in memory for the current visit.

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/mokoneluna-art/batch42-bakery.git
   cd batch42-bakery
   ```

2. Open `index.html` in a browser, or serve the folder:

   ```bash
   python3 -m http.server 8000
   ```

   Then visit [http://localhost:8000](http://localhost:8000).

A local server is recommended so clipboard copy and location sharing work reliably.

## Project structure

```text
batch42-bakery/
├── index.html    # Markup, styles, menu data and app logic
└── README.md
```

Bakery contact details, working hours, bank details, the delivery fee and swap or topping prices are set in the `BAKERY`, `DELIVERY_FEE` and `PRICING` constants near the start of the script in `index.html`.
