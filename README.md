# Tavola — Restaurant Operations Dashboard

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/tavola-restaurant-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive, runnable HTML/CSS/JavaScript recreation of the uploaded 13.37-second screen recording (720 × 1280, 30 fps).

## Run
1. Extract `tavola-restaurant-dashboard.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. No npm installation or build step is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## What the supplied video shows

The recording shows a dark navy restaurant-management interface branded **tavola**, for **The Olive Room**. The visible top navigation includes Overview, Orders, Floor, Reservations, Menu, and a few management/insight areas.

### 1. Overview — “Tonight's Service”
- Revenue today: **$4,701**
- Covers today: **91**
- Average order value: **$51.66**
- Table turnover: **2.4×**
- Live service revenue chart with Revenue / Tickets / Covers selector
- Dining room occupancy gauge (54%)
- Upcoming reservations and orders in progress
- Team-on-shift panel

### 2. Orders
A ticket list and status view for the service team. The recreation includes sample orders with table/pickup, items, time, total and ticket status.

### 3. Kitchen Board
A kanban-style kitchen display with four columns:
- New
- Preparing
- Ready
- Served

The recording shows pastel ticket cards in the columns and a narrow kitchen summary panel. The recreation supports dragging cards between columns and advancing a ticket with its Next button.

### 4. Floor
A dining-room floor plan with numbered table blocks and status colors for occupied, reserved and available tables. Selecting a table shows a small demo notification.

### 5. Reservations
Upcoming guest bookings with time, guest name, party size, table and status. Includes a guest search and add-reservation dialog.

### 6. Menu
Dish cards with food photography, descriptions, category, price, food-cost percentage, sold count and availability toggle. A sold-out item can be switched back on.

### 7. Flow
A visual order-service flow with connected steps. “Run flow” highlights each step in sequence.

### 8. Sales Reports
Revenue summary, category mix, hourly sales heatmap and top-selling dishes.

## Source-code extraction note

**Important:** This supplied video is a screen recording of the running Tavola product UI. It does not show a source-code editor or readable HTML/CSS/JavaScript source panel. Therefore there is no original source code to transcribe from this particular video. The files in this project are a fresh implementation reconstructed from the visible interface, labels, metrics, colors and interactions. Sample records and some details are illustrative where the recording does not expose underlying data.

## Files
- `index.html` — app shell, sidebar, topbar and modal.
- `styles.css` — dark navy restaurant dashboard, ticket board, floor plan, menu and responsive layout.
- `app.js` — local demo data, navigation, order status, drag-and-drop kitchen board, reservations, menu toggles, flow animation and CSV export.
- `README.md` — video observations and run guide.

## Implemented interactions
- Navigate between all eight sections.
- Add orders, dishes and reservations.
- Change order status from the Orders list.
- Drag kitchen tickets between status columns.
- Mark menu dishes available / sold out.
- Search reservations.
- Select floor-plan tables.
- Simulate the service flow.
- Export current sample orders as CSV.

## Limitations
This is a frontend-only recreation. No POS, payment terminal, kitchen printer, booking provider, inventory database, staff accounts or restaurant backend is connected. All records are local demo data; actions update the browser UI only.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
