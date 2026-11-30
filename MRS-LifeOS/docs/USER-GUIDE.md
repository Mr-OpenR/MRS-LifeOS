# User guide

## First use
1. Start the server and open the exact localhost URL from README. Create a strong unique passphrase. Do not use a real password for demonstrations.
2. Navigate using the left menu (horizontal scroll on narrow screens). Settings sets reporting currency, theme, and local AI engine/model. Currency selection filters financial reports rather than converting them.
3. Add records with Add record, complete fields, Save record. Edit and Delete act on individual entries. Search filters when you finish changing the filter. Export CSV uses filtered rows; download a CSV template before import. Import appends, not replaces; check duplicate records. Use one editing tab at a time.

## Finance
Create unique account names and opening balances in their currency. Record positive amounts, dates, category and notes. Income adds to account balance; Expense and Interest subtract; Refund adds; Debt principal subtracts cash but is not classified as expense; Transfer subtracts source and adds destination, excluding income/expense totals. Accounts cannot be renamed, deleted or change currency while referenced. Use separate currencies and do not enter cross-currency transfers as one transfer: this version does not perform FX reconciliation. Opening balances are cash balances, not income. Dashboard shows cash surplus = income - expense - interest - principal + refund. Credit card payments should be classified according to their nature to avoid double counting. It is not a full double-entry ledger, tax tool, or investment valuation engine. Budgets/debts/savings/assets are tracking registers; no automatic amortization or forecast.

## Memory and skills
Create memories with kind, source, confidence and notes. Confirm facts yourself. Global search matches words across modules. AI retrieval is lexical, not embeddings; only explicitly selected confirmed memories/knowledge and aggregate finance context are sent. Skills are prompt templates selected by the user; no automated access to APIs or record-writing. Save chat only when desired. Review AI claims before copying them to Memory. Conversation history is a register, not a persistent chat-thread replay.

## Mind maps
Add a root node with no parent, then add child nodes selecting its parent title. Use Edit to change parent or name. Deleting a node detaches direct children. Export SVG for diagrams; print for PDF. Tree layout is automatic, no freeform drag-and-drop, cross-links, semantic graph or auto-generation.

## OCR
Start Ollama with the GLM-OCR model installed. Select image and recognition type. Review the extracted text against original. Edit text in result box, save to knowledge, or download a text file. Input image is not retained in vault. Split PDF pages into images externally. Never treat recognized figures as verified; reconcile against original bank statement.

## Health / habits / family
Health rows hold measurement name, date, value, unit and notes (e.g. glucose value and mg/dL). Do not use AI to diagnose or change medications. Habits: one row per scheduled habit occurrence; choose Done when complete. Dashboard completion is Done / recorded occurrences, not an estimate of unrecorded activity. Family module stores relationship and date with notes. Protect children's records. Calendar is a dated register, not notification service. Automation module stores review rules only; no background scheduler.

## Reports and backup
Reports select month and module; undated records remain visible in their respective reports. Print / Save as PDF opens browser print dialog; choose paper size, margins and destination. Browser print UI supports PDF on typical desktop platforms; mobile print/share steps differ. Export encrypted vault before changing origins/browser or app versions. Restore from Settings or locked screen, enter source password, confirm replacement. Plain exports are sensitive. Never upload them to GitHub. Test restore using an empty browser profile periodically.
