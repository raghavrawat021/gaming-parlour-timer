# Gaming Parlour Timer

A lightweight, real-time pool table timer system built with HTML, CSS, JavaScript, and **Firebase (Firestore + Auth)**, hosted on **GitHub Pages**.

Customers scan a table-specific QR code on their phone to request playing time. The request appears live on the owner's password-protected counter dashboard—the countdown only starts after the owner clicks **Accept & Start**.

## Quick Links

- **Owner Counter Desk:** [Open `owner.html`](https://raghavrawat021.github.io/gaming-parlour-timer/owner.html)
- **Customer QR Page (Table 1):** [Open `table.html?table=Table+1`](https://raghavrawat021.github.io/gaming-parlour-timer/table.html?table=Table+1)

## How It Works

1. **Customer (`table.html`)** scans a table QR code, selects a slot (`30 min`, `1 Hour`, `90 min`, or `2 Hours`), chooses **Cash at counter** or **UPI**, and sends a request.
2. **Owner (`owner.html`)** signs in with Firebase Email/Password, receives an instant chime, and clicks **Accept & Start** or **Deny** (with an optional reason).
3. **Live Sync:** Once accepted, the countdown runs simultaneously on both screens. The owner can extend time (`+15m` / `+30m`), end a session, or clear history.

## Repository Files

| File | Purpose |
| :--- | :--- |
| `table.html` | Public customer-only request and countdown page (no owner controls inside). |
| `owner.html` | Password-gated owner dashboard for approving/denying requests and tracking active tables. |
| `index.html` | Redirects the base URL to `owner.html` (if updated). |

## Table QR URLs

Use one QR code per table by changing the `table` query parameter:

- Table 1: `https://raghavrawat021.github.io/gaming-parlour-timer/table.html?table=Table+1`
- Table 2: `https://raghavrawat021.github.io/gaming-parlour-timer/table.html?table=Table+2`
- Table 3: `https://raghavrawat021.github.io/gaming-parlour-timer/table.html?table=Table+3`

## Tech Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript (ES Modules)
- **Backend & Real-Time Sync:** Firebase Firestore
- **Authentication & Security:** Firebase Email/Password Auth + Firestore Security Rules locked to the Owner UID
- **Hosting:** GitHub Pages
