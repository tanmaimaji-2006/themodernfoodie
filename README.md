# 🍔 The Modern Foodie — QR Table Ordering & POS System

A lightweight, real-time web-based QR ordering, billing, and combined Kitchen/Admin management system built for **The Modern Foodie**.

- **Live Customer Menu:** [https://themodenfoodie.vercel.app](https://themodenfoodie.vercel.app)
- **Kitchen & Admin Panel:** [https://themodenfoodie.vercel.app/admin.html](https://themodenfoodie.vercel.app/admin.html)
- **Contact / WhatsApp:** `8372940281`
- **UPI ID:** `Q962441794@ybl`

---

## ✨ Features

### 📱 Customer Menu (`index.html`)
- **Table-Specific Ordering:** Supports URL parameter `?table=1` to `?table=10` to auto-select the customer's table.
- **Categories & Search:** Quick filtering across *Rolls, Chowmein, Pasta, Burgers, Sandwiches, Pizza,* and *Specials & Combos*.
- **Half / Full Variants:** Built-in size toggles for Chowmein and Pasta items.
- **Veg / Non-Veg Indicators:** Clear visual markers for dietary preference.
- **Payment Options:**
  - **Direct UPI Payment:** Dynamic QR code + UPI app deep link (`GPay`, `PhonePe`, `Paytm`) with optional UTR input.
  - **Pay at Counter:** Cash/UPI payment option after placing the order.
- **Instant Digital Bill:** Thermal-receipt style printable bill with WhatsApp order sharing (`wa.me/918372940281`).
- **Live Order Tracker:** Real-time 4-step progress tracker (*Pending → Preparing → Ready → Served*) with live kitchen messages.

### 👨‍🍳 Combined Kitchen & Admin Panel (`admin.html`)
- **4-Digit PIN Lock:** Protects the staff panel from customer access (Default PIN: `1234`).
- **Live Orders (Kitchen):**
  - Real-time order feed synced via Firebase Realtime Database.
  - Filter orders by *Active*, *Completed*, or *All*.
  - One-click status updates (*Preparing*, *Ready*, *Served*) and custom messages sent directly to the customer's tracker.
  - Live stats for active orders, pending count, completed orders, and total revenue.
- **Menu Manager (Admin):**
  - Toggle item stock (*In Stock* / *Out of Stock*) with instant sync to all customer phones.
  - Add, edit, or delete dishes and update single/half/full prices.

### 🖨️ QR Code Generator (`qr.html`) *(Local / Optional)*
- Generates print-ready PNG cards for **Table 1–10** and **Admin & Kitchen** access.
- One-click individual PNG downloads powered by `QRious`.

---

## 📂 Project Structure

```text
├── index.html   # Customer-facing QR Table Menu & Live Order Tracker
├── admin.html   # Combined Kitchen & Admin Panel (PIN-protected)
└── README.md    # Project documentation
