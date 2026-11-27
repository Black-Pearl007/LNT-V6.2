# Trip Ledger

A simple, free trip and billing ledger for a small transport business. It runs as one web page (installable on a phone like an app), works without internet, and can share data between the owner's and staff's phones through a free Google Sheet.

Version 6.8 · MIT licence

## What it does

- **Trips:** record each trip with client, route, vehicle, driver, amount, halt, toll and other charges, advance received, e-way bill number and more. Every trip gets its own number.
- **Clients and payments:** keep a running balance for each client. Payments are matched to the oldest unpaid trips, so each trip shows Paid, Part paid or Unpaid.
- **Invoices:** print or save as PDF, send on WhatsApp or by email. Optional GST (CGST + SGST, or IGST), up to three bank accounts, amount in words.
- **Hired vehicles (Hired tab):** track vehicles you hire from other owners, what you owe them, and what you have paid. Tick one or more vehicles to make a hire bill for the owner.
- **Statements and summaries:** client statement, monthly summary of all clients, vehicle summary and reports. Each can be printed or downloaded as Excel (CSV).
- **Diesel, expenses, drivers, vehicle documents:** simple screens for the daily costs, with reminders.
- **Works offline:** entries are saved on the phone and sent to the shared sheet when the internet returns.
- **Owner and staff logins:** staff can add and edit entries but cannot delete, change settings or see owner-only figures.

## Numbering

| Document | Format | Example |
|---|---|---|
| Trip | `LNT-` plus a running number, never reused | `LNT-0110` |
| Invoice for one trip | the trip's own number | `LNT-0110` |
| Invoice for several trips (collective, monthly) | `LNT-` + year and month + sequence | `LNT-2611-011` |

- A single-trip invoice shows only one number at the top. A collective invoice shows its own number and has a **Trip no** column.
- A trip can have only one invoice. Opening it again later shows the same invoice, not a new number.
- In shared mode the server gives out trip and invoice numbers, so two phones can never get the same one. A trip entered with no signal gets its number when the phone next syncs.
- Single-trip numbers do not move the collective sequence.
- The invoice prefix can be changed in **More**. Older invoices keep the prefix they were made with.

## Invoice rules

- **Delete window:** an invoice can be deleted only within **1 hour** of being made. After that it is locked, so the numbers stay in order. The server enforces this too.
- **Signature:** every invoice reads "For YOUR COMPANY, Authorised Signatory, Computer-generated invoice. No signature required." If a client asks for a signed copy, print it and sign and seal it by hand.
- **Paid, unpaid and part paid, each on its own:** the invoice page ("Trips to include"), client statement, monthly summary and trips list can each show All, Unpaid + part paid, Unpaid only, Part paid only, or Paid only.

## Hired vehicles

1. Enter the vehicle number and **Outside vehicle hire** (what you pay the owner) on the trip.
2. The vehicle appears in the **Hired** tab. Optionally save the owner's name, phone and bank or UPI details.
3. Use **Pay owner** to record each payment.
4. Tick vehicles and tap **Make bill for ticked vehicles** to produce a statement of trips, payments and balance to give to the owner. You do not need the owner's name saved first.

Each vehicle card shows the hire total, what you paid, the balance, and the clients' payment status for its trips. "Settled" appears only when real hire exists and is fully paid; a vehicle with no hire amount shows "Hire not entered".

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app. |
| `sw.js` | Offline cache. Keep its version in step with `APP_VER` in `index.html`. |
| `manifest.json` | Lets the app be added to the home screen. |
| `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png` | App icons. |
| `Server.gs` | Google Apps Script server for the shared ledger (goes in Google, not on the website). |
| `HOSTING.md` | How to put the app online for free. |
| `ONLINE-SETUP.md` | How to set up the shared online ledger. |
| `.gitignore` | Keeps private setup and backup files out of the repository. |
| `LICENSE` | MIT licence. |

## Getting started

1. **Host the app:** upload `index.html`, `sw.js`, `manifest.json` and the four icons together to a free host such as Cloudflare Pages. See [HOSTING.md](HOSTING.md).
2. **Shared ledger (optional):** create a Google Sheet, paste `Server.gs` into Apps Script, deploy it as a web app, and put the link in `SERVER_URL` in `index.html`. See [ONLINE-SETUP.md](ONLINE-SETUP.md).
3. **First login:** the first person to log in creates the owner account. Enter your business, bank and GST details once in **More**.
4. **Other phones:** open the same app link, log in with the username and password the owner made for each person, then choose **Add to Home screen**.

Without the server link, the app works on a single device and keeps data only in that browser. Save backups from **More** regularly.

## Updating

1. Paste the new `Server.gs` into Apps Script, then **Deploy**, **Manage deployments**, edit the existing deployment and choose **New version**. Do not create a new deployment, or the link changes.
2. Upload the new `index.html` and `sw.js` to your host.
3. Open the app online once as the owner. Old trips are numbered automatically the first time.

## Privacy and safety

- The published website code must contain no bank details, signature or GST number. Enter them in **More** after logging in; they are stored in your Google Sheet.
- Never publish your server link or real data in a public repository. Use a separate demo copy with sample values.
- Indian tax and GST rules usually require business records to be kept for about 6 years. Confirm with your accountant before using the old-record clean-up, and always save the archive first.

## Troubleshooting

- **Fonts look plain:** check that the stylesheet link near the top of `index.html` points to `fonts.googleapis.com`, not to your server link.
- **Phone shows the old version:** open the app online for a few seconds, then close and reopen it.
- **A trip shows no number:** it has not synced yet. Wait for "Synced" in the status line.
- **Bank details missing on a new phone:** log in as the owner and let it sync first; do not re-enter them until it has finished.

## Licence

MIT. See [LICENSE](LICENSE).
