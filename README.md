# StockSense

**Smart stock for small shops. Never run out of what sells. Never overstock what doesn't.**

Live demo: _add your Vercel link here_

## Problem
Small shop owners (kirana, medical, stationery) track stock in a notebook or from memory. This causes three losses: popular items run out without warning, slow items tie up money on the shelf, and the owner cannot see which products actually earn profit. Big retailers use costly software; small shops cannot.

## Chosen vertical
Industries / Business: inventory management, business analytics and intelligent decision-making for small businesses.

## Solution
StockSense is a simple web app where the owner records products and sales. It then tells the owner what to do:

- **Low stock alert:** stock is at or below the reorder level.
- **Days of stock left:** current stock divided by the average daily sales of the last 30 days.
- **Reorder suggestion:** quantity that covers about 15 days of sales.
- **Slow moving:** no sale for 14 days or more.
- **Overstocked:** more than 90 days of stock at the current sales speed.
- **Shop Health Score:** a 0 to 100 score that summarises how healthy the stock is.

## Features
- Dashboard: today's sales, stock value, low-stock and slow-moving counts, 30-day sales and profit chart, top 5 sellers, health score
- Inventory: add, edit, delete products with search, filter and sort
- Sell: record a sale, stock reduces automatically, overselling is blocked
- Alerts: reorder now, slow moving, overstocked, with one-tap restock
- Reports: profit by category and by product (7 days, 30 days, all time) and CSV download
- Engagement: XP, levels, daily streak, badges and confetti to encourage daily use
- Responsive on phones, automatic dark mode, keyboard accessible, respects reduced-motion settings

## Approach
1. Pick a real problem small shops face every day.
2. Keep the logic simple and explainable (averages and thresholds), so owners can trust it.
3. Pre-fill realistic sample data (19 products, 30 days of sales) so the app is useful on first open.
4. Validate every input and sanitise text; escape all text before showing it; guard CSV export against formula injection.

## Technology stack
HTML, CSS and vanilla JavaScript in a single file (`index.html`). No frameworks, no backend, no build step. Charts are drawn with inline SVG. Hosted on Vercel.

## Assumptions
- Data is stored in the browser (localStorage) for this demo. A real product would add a database and login.
- Sales use the selling and cost price at the time of sale.
- Sample data is generated for demonstration; "Reset demo data" restores it.
- Amounts are in Indian rupees.

## Run locally
Open `index.html` in a browser. No installation needed.

## Deploy
Push this repository to GitHub (single `main` branch), import it on vercel.com and click Deploy.
