# Test guide and validation report

Run `npm test` (Node.js 22+). No npm install required. Tests use synthetic data and temporary server snapshots, not personal information. GitHub Actions runs the same suite on Linux, Windows and macOS when pushed.

Validation performed in the preparation environment: Node 22.16.0 on Linux. Eight automated tests passed: minor-unit arithmetic, transfer/refund/debt accounting, CSV escaping and roundtrip, memory search, encrypted vault/wrong password/tampering, schema duplicate rejection, HTTP static routes/authentication/snapshot revision conflict, and local text/OCR adapters against a mock upstream. JavaScript syntax checks passed. A managed Chromium policy blocked navigation to the test localhost address, so no real browser UI, PWA installation, offline cache, browser PDF generation, mobile or accessibility test was completed here. Real Phi-4 Mini/GLM-OCR inference and hardware throughput have not been measured. Mock responses validate API payload and response routing, not AI accuracy. Windows/macOS CI workflow is provided but not yet run on GitHub.

## Browser acceptance checklist (run on target devices)
1. Open localhost, create vault, lock, unlock; wrong password must fail. Refresh and confirm persistence. Check dev console for errors.
2. Import `samples/accounts.csv` then `samples/transactions.csv`. Select November 2026/SAR. Expected income 5000, expense + interest 325, principal 200, surplus 4475; Demo bank 5375, Demo cash 200. Transfer must not affect income/expense.
3. Add/edit/delete a task and health entry. Import sample memories, skills and mind maps. Search 'weekly'. Export mind map SVG, CSV and report PDF via print dialog; inspect content and pagination.
4. Export encrypted backup, restore in a clean browser profile, check data. Use two devices and verify stale snapshot push returns a conflict instead of overwriting. Turn off network after shell caches and test offline reload/unlock; no AI or sync expected offline.
5. Set local token with Ollama running. Ask a synthetic question with and without selected memories. OCR a synthetic receipt or image of text/table; verify extracted numbers against original. Confirm explicit saving only.
6. Test mobile narrow layout, PWA Add to Home Screen, device lock/unlock, backup/restore and print/share PDF over trusted HTTPS. Check iOS/Android storage behavior. Record device/browser versions. Do not use sensitive records until acceptance and security review.
