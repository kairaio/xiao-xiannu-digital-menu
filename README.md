# Xiao Xiannu Japanese Cuisine — Digital Menu & Delivery Demo

Restaurant digital-ordering demonstration for **小仙女日式料理 / Xiao Xiannu Japanese Cuisine**, recorded in the project as a Cambodia-based restaurant.

## Purpose
Provide a mobile-first restaurant menu, cart, checkout, messaging handoff, and delivery-operations demonstration.

## Features documented in the project
- Restaurant menu and food photography.
- Multi-item cart, quantity controls, removal, and item notes.
- Delivery, Pickup, and Dine-In checkout.
- Subtotal, delivery-fee, and grand-total calculation.
- WhatsApp / Telegram order-message handoff.
- Customer order-tracking interface.
- Driver Mode with multiple delivery stops.
- Admin order dashboard and delivery-status controls.

## Demo accuracy and limitations
Menu browsing, cart, calculations, checkout form, and message generation are described as functional frontend behavior. Driver movement, live GPS, real-time backend synchronization, and multi-device tracking are simulations unless separately connected to a production backend.

The previous project README records that one set menu was intentionally excluded pending confirmation of its official name and contents. Admin WhatsApp and Telegram contacts were intentionally not hard-coded pending restaurant confirmation. Recheck current source before assuming these details remain unchanged.

## Development
Requires Node.js 22 or newer.
```bash
npm install
npm run dev
npm run build
```

## Production requirements
Before launch, confirm menu and prices, contact details, restaurant opening hours, delivery zones, privacy notice, backend persistence, authentication, real GPS permissions, and order-status integrity. A generated message or simulated driver location is not a confirmed order or live tracking.

## Current status
**Frontend demo / prototype.** Production order processing, payment, and live driver tracking must be verified separately.
