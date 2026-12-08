# Safety

The bots are built on one assumption: something will eventually go wrong, whether that's a convincing email, a poisoned PDF, or a confused bot. The design keeps the damage small.

## The rule

The AI proposes. Checks confirm. Exact matches go straight in as unposted invoices. A person approves every exception. Kinetic stays the system of record.

## What bots can't do

No bot can:

- post an AP invoice
- pay a vendor
- change vendor bank or remit-to details
- create or edit a vendor

The most a bot can write into Kinetic is an **unposted** invoice, its text history, and its attachments. Posting and payment stay with people working in Kinetic.

## People stay in charge

- **Exact matches only go touchless.** If anything about an invoice isn't a clean match, it waits for a person, usually the buyer on that PO.
- **Approvals come from people.** A bot can't approve its own work or issue its own approval.
- **Suggestions are never auto-picked.** When a vendor, PO, or part is unclear, the bots show possible matches and a person chooses.
- **Cross-references are add-only.** A confirmed part mapping can be added to Kinetic's vendor part cross-reference, never changed or deleted.
- **Holds aren't rejections.** An invoice waiting for its receipt is held and checked again, never thrown out.

## Fraud and injection resistance

- Document text is treated as data, never as instructions. Instruction-like or bank-change wording in an invoice is flagged for a person.
- A remit-to on an invoice that differs from Kinetic's vendor record is flagged as suspicious.
- Remit-to or bank change letters are forwarded to the vendor correspondence bot and flagged as sensitive. Bots never act on them.
- Even if a bot were fooled, it has no tool that could change a bank account, skip a person, or post.

## Accountability and access

- **Audit log.** Every bot action and every question a connected bot asks is logged.
- **Scoped access.** Buyers see only invoices on their POs. Vendors see only their own invoices. Vendor AR bots and buyer bots are read-only and scoped the same way.
- **Invoice links need sign-in.** The link attached in Kinetic shows nothing until the person signs in.
- **Kill switch.** Writes can be switched off at once.

## About this demo

The demo uses fictional data and does not connect to a live Kinetic system. Production controls belong in the client's Kinetic environment and are set up there.

Questions? [siegelsoftware.com](https://www.siegelsoftware.com/contact.html) · (949) 433-4919 · [mike@siegelsoftware.com](mailto:mike@siegelsoftware.com)
