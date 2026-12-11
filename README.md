# 📒 SHOP CALC — Digital Khata & Shop Ledger

**SHOP CALC** is a fast, zero-dependency, offline-first digital ledger (*Khata / Udhaar book*) built in a single HTML file. Designed for small shopkeepers and local businesses, it helps track customer orders, credit given, money lent/borrowed, loans, monthly profit & loss, and one-tap WhatsApp payment reminders.

---

## ✨ Key Features

- **📊 Real-Time Financial Summary:** Instantly view **You Will Get**, **You Will Pay**, **Net Balance**, and **Active Orders Count** right from the header.
- **🛒 Flexible Order Counting Modes:** Switch between **Shop Orders Only** (counts only dedicated shop orders) and **Every Entry Counts** (counts every ledger transaction), plus mark individual credit or sale entries as shop orders.
- **📱 Responsive Fixed Navigation:** Clean sticky top navbar on desktop and thumb-friendly bottom navigation bar on mobile with live pending count badges.
- **💬 One-Tap WhatsApp Reminders:** Automatically generates a polite payment reminder message with the customer's pending amount and due date.
- **📈 Monthly Profit & Loss (P&L):** Track monthly sales revenue against shop expenses with automatic net profit/loss calculation.
- **🔍 Instant Search & Status Filters:** Filter entries by **All**, **Pending**, **Overdue**, or **Settled**, or search by customer name, note, or amount.
- **💾 Offline Storage & JSON Backup:** All data is saved locally in the browser (`localStorage`) with built-in **Export** and **Import** JSON backup buttons.
- **🌗 Dark & Light Mode + Multi-Currency:** Supports system or manual dark/light themes and multiple currencies (`₹`, `$`, `€`, `£`, `৳`, `Rs`, `AED`).

---

## 🚀 How to Use

1. **Run Locally:** Download `SHOP-CALC.html` and double-click to open it in any web browser—no installation, server, or internet connection required.
2. **Host Free on GitHub Pages:**
   - Go to your repository **Settings → Pages**.
   - Under **Build and deployment**, select **Deploy from a branch** (`main` / `root`) and click **Save**.
   - Rename `SHOP-CALC.html` to `index.html` if you want it to load automatically at your GitHub Pages URL.

---

## 🛠️ Tech Stack

- **HTML5** (Semantic structure & native `<dialog>` modals)
- **CSS3** (Custom properties, responsive Grid/Flexbox, safe-area insets, Dark Mode)
- **Vanilla JavaScript** (Zero external frameworks or libraries)
