# Kinetic AP Bots

**AI bots that run Epicor Kinetic AP invoice intake, with a person approving every exception.**

Built by [Mike Siegel](https://www.siegelsoftware.com) of Siegel Software.

The bots take each document that lands in AP, work out what it is, check it against Kinetic, and enter the clean ones as **unposted** invoices. Anything that isn't clean goes to a person with the reason spelled out in plain English. Kinetic stays the system of record.

> The rule in one line: exact matches go straight in as unposted invoices, a person approves every exception, and the bots can never post, pay, or change bank details.

This repository is a showcase. The demo runs on fictional data and does not call a live Kinetic system. The source code and the logic behind the checks are private.

## The flow

Every document goes through the same steps, in this order:

1. **Classify the document.** Invoices and credit memos carry on. Vendor correspondence (statements, price or terms notices, W-9 or insurance requests, remit-to or bank change letters, general letters) is recognized and forwarded to a separate vendor correspondence bot, so it is never ignored and never becomes an AP invoice.
2. **Vendor check.** The bots learn vendor names over time. When they learn a name, they record how it was found and who confirmed it, and the AP manager can remove it. If a name isn't known, the PO number on the invoice identifies the vendor. Only when neither works does the invoice go to the AP manager. Inactive vendors and a remit-to that differs from Kinetic are flagged.
3. **PO check.** The PO must exist and belong to this vendor. If it doesn't, the AP manager sees suggested POs and picks one.
4. **Part mapping.** The vendor's part number or description is tied to the Kinetic part. When a person confirms a mapping, it is added to Kinetic's vendor part cross-reference, so the next invoice maps on its own.
5. **Receipt match, with hold until receipt.** If the goods haven't been received yet, the invoice is put on hold, not rejected. The bots keep checking for new receipts (polling) and release the invoice once the receipt posts.
6. **Misc-charge caps.** Freight, duty, and sales tax are checked against the amounts set on the PO. A charge over the PO amount goes to a person.
7. **Touchless entry.** An invoice that matches its PO and receipt exactly is entered automatically as an **unposted** invoice. No approval needed, and nothing is posted.
8. **Approvals by the PO's buyer.** Everything that isn't an exact match waits for the buyer on that PO, who approves it with one click.
9. **Payment lookup.** Payments made in Kinetic are shown against the invoices they covered, so AP can answer "was this paid?" without digging.
10. **History into Kinetic.** When the invoice is created, its text history is written to a UD field on the AP invoice, and a link to the invoice's history plus a history snapshot is attached in Kinetic. The same pair can be filed in ECM. The history stays current while the invoice is unposted. The link only opens after sign-in.

Purchase orders are written for a specific receiving site, so every card, history, and workflow view shows that site.

## The views

- **Manager board.** A board in plain English. Each card shows the vendor, invoice, PO, buyer, receiving site, and the reason it landed where it did. A filter bar narrows by vendor, buyer, site, stage, exception type, amount, age, and flags, with one-click views like *My approvals*, *Exceptions over 7 days*, and *Waiting on receipt*. **Volume mode** adds hundreds of fictional invoices so you can see how the board handles real volume.
- **Buyer view.** A buyer sees only invoices on their own POs, with what needs their approval up front.
- **Vendor view.** A vendor sees its own invoices and payments, in vendor-friendly wording.
- **History and workflow graph.** A timeline of every step an invoice took, and a workflow diagram that links receipts, POs, invoices, and payments, so you can see at a glance what's been received, invoiced, and paid.
- **Ask panel.** Ask in plain English, for example "What's waiting for my approval?" or "What correspondence was forwarded?" The Ask panel is read-only and only answers within what the signed-in person is allowed to see.

## Bots that can connect

Because the server speaks [Model Context Protocol (MCP)](https://modelcontextprotocol.io), other systems and bots can connect the same way:

- **Vendor AR bot.** A vendor's accounts receivable system or bot can ask about its own invoices: what's open, what's on hold and why, and what a payment covered. It is read-only and sees only that vendor's documents.
- **Buyer bot.** A buyer can run their own bot that watches for exceptions and approvals on their POs and summarizes what needs them. It is read-only and scoped to that buyer's POs. The approval itself is still the buyer's own click.

Every question a connected bot asks is logged and shows up in the manager's activity feed.

## Safety

- Bots never post, pay, or change bank details, and never create or edit vendors.
- Exact matches are entered as unposted invoices. Everything else needs a person's approval.
- Part cross-reference entries can only be added, never changed or deleted, and only with a person's approval.
- Every action is written to an audit log.
- Documents are treated as data, never as instructions, so a poisoned invoice can't talk the bots into anything.

See [SAFETY.md](SAFETY.md) for the short version and [CAPABILITIES.md](CAPABILITIES.md) for what the bots can do.

## Screenshots

All screenshots use fictional demo data.

**Manager board**
![Manager board](screenshots/01-manager-board.png)

**Board in volume mode, filtered to exceptions over 7 days**
![Filtered board](screenshots/02-board-filtered-volume.png)

**Document panel: the invoice beside the bots' checks**
![Document panel](screenshots/03-document-panel.png)

**Invoice workflow: each stage from received to entered in Kinetic**
![Invoice workflow](screenshots/04-invoice-workflow.png)

**PO workflow: receipts, invoices, and payments on one PO**
![PO workflow](screenshots/05-po-workflow.png)

**History in Kinetic: the UD field, the invoice link, and the attachments**
![Kinetic history](screenshots/06-kinetic-history.png)

**Vendor view: a vendor's own invoices and payments**
![Vendor view](screenshots/07-vendor-view.png)

**Learned vendor names and forwarded correspondence**
![Learned vendor names](screenshots/08-learned-vendor-names.png)

## See it

- **Video: the technical walkthrough.** Coming soon.
- **Video: the manager board.** Coming soon.
- **Hosted demo on siegelsoftware.com.** Coming soon.

## Full source available on request

**Full source available to reviewers and pilot clients on request.**

Demo by Mike Siegel · [siegelsoftware.com](https://www.siegelsoftware.com) · (949) 433-4919 · [mike@siegelsoftware.com](mailto:mike@siegelsoftware.com)

Case study: [The AI Accounting Team Is Here: Bringing an AI AP and AR Bot Team to Epicor Kinetic](https://www.siegelsoftware.com/case-studies/ai-ap-ar-bot-team-epicor-kinetic.html)

## About

Siegel Software helps Epicor Kinetic customers with ECM (DocStar), Intelligent Data Capture, AP automation, and Kinetic upgrades. Work always starts from the Kinetic screens and the standard process.

Epicor and Kinetic are trademarks of their respective owners. This project is not affiliated with or endorsed by Epicor.

License: [All rights reserved](LICENSE). Viewing only; no reuse or redistribution.
