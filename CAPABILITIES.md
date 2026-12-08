# What the bots can do

Plain-English list of the things the bots and the people around them can do. Tool names are the MCP tool names; details of how each one works are not included here.

## Intake

| Capability | Tool | In plain English |
|---|---|---|
| Sort incoming documents | `classify_document` | Tells invoices and credit memos apart from vendor correspondence. |
| See forwarded correspondence | `get_forwarded_correspondence` | Lists the statements, notices, and letters handed to the vendor correspondence bot. |

## Vendor and PO

| Capability | Tool | In plain English |
|---|---|---|
| Check the vendor | `check_vendor` | Identifies the vendor, using learned vendor names and, if needed, the PO on the invoice. |
| Look up a vendor | `find_vendor` | Finds a vendor from what's printed on the invoice. |
| See learned vendor names | `get_learned_vendor_names` | Shows the vendor names the bots have learned and who confirmed them. |
| Confirm or assign a vendor | `confirm_vendor`, `assign_vendor` | The AP manager confirms the vendor on an exception. |
| Assign a PO | `assign_po` | The AP manager points an invoice at the right PO. |

## Matching and entry

| Capability | Tool | In plain English |
|---|---|---|
| List open receipts | `get_open_receipts_for_vendor` | Shows what a vendor has delivered that hasn't been invoiced yet. |
| Check the match | `validate_match` | Checks an invoice against its PO and receipts and says whether it matches, should wait, or needs a person. |
| Check misc charges | `check_misc_charges` | Checks freight, duty, and sales tax against the PO amounts. |
| Confirm a part mapping | `confirm_part_mapping` | A person confirms a part mapping; it is added to Kinetic's vendor part cross-reference. |
| Enter an unposted invoice | `create_ap_invoice` | Enters an unposted AP invoice: automatically for exact matches, with a person's approval otherwise. |
| Attach the invoice PDF | `attach_pdf` | Attaches the invoice document to the unposted invoice. |

## Holds and waiting

| Capability | Tool | In plain English |
|---|---|---|
| Put an invoice on hold | `place_invoice_on_hold` | Holds an invoice until the goods are received. |
| See held invoices | `list_held_invoices` | Lists invoices waiting for a receipt, with the reason. |
| Recheck held invoices | `recheck_held_invoices` | Looks for newly posted receipts and releases invoices that can now be matched. |
| See what's waiting | `list_waiting_invoices` | Lists invoices waiting for a receipt, an approval, or a part mapping confirmation. |

## The work queue

| Capability | Tool | In plain English |
|---|---|---|
| See the board | `list_queue`, `get_work_item` | Lists queue items with the same filters and quick views as the board. |
| Manage queue items | `register_source`, `create_work_item`, `update_work_item_status`, `link_work_items`, `log_activity` | Tracks documents and notes in the work queue. |

## History and payments

| Capability | Tool | In plain English |
|---|---|---|
| Invoice history | `get_invoice_history` | Shows every step an invoice went through. |
| Workflow view | `get_document_flow` | Shows how receipts, POs, invoices, and payments connect. |
| Search documents | `search_documents` | Finds invoices, POs, and receipts by number, vendor, or text. |
| Write history to Kinetic | `write_kinetic_history` | Writes the text history to a UD field on the unposted AP invoice. |
| Attach the invoice link | `attach_invoice_link` | Attaches the invoice's history link to the Kinetic invoice. |
| File in ECM | `file_in_ecm` | Files the link and history snapshot in ECM. |
| What Kinetic holds | `get_kinetic_history` | Shows the history Kinetic holds for one invoice. |
| Payment lookup | `get_invoice_payments`, `get_payment` | Shows the payments Kinetic made against an invoice or a payment number. |

## Connected bots

| Capability | Tool | In plain English |
|---|---|---|
| Vendor AR bot | `my_open_invoices`, `my_invoice_status`, `my_invoice_payment`, `my_payment`, `my_statement` | A vendor's AR system asks about its own invoices and payments. Read-only. |
| Buyer bot | `list_queue`, `get_invoice_history`, `get_document_flow`, `get_kinetic_history`, `search_documents` | A buyer's own bot watches exceptions and approvals on that buyer's POs. Read-only. |

## Not available to any bot

There is no tool to post an invoice, pay a vendor, change bank or remit-to details, or create or edit a vendor.
