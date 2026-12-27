# Hsab

A mobile-first ledger for big expenses, investments and zakat (Maliki, following Morocco's 2025 fatwa, with classical options).

**No personal data lives in this repository.** Entries are saved in your browser. Never commit a backup file or CSV here.

## Use it
1. Open the page on your phone and choose "Add to Home Screen".
2. Open a backup file, or create a project and import a CSV with `value`, `note` and `date` columns.
3. Add savings, investments and debts, then set your Hijri zakat date.

## Sync between devices (optional)
1. In the app, tap Keep it safe. Create a separate **private** repository, for example `hsab-data`, with a README so it is not empty.
2. Create a fine-grained token limited to that repository, with Contents set to read and write.
3. In the app, set a passcode, then enter both under Settings, Sync between devices. Repeat on each device with the same passcode.

The app refuses to sync to a public repository.

## Files
`index.html` is the whole app, with no build step or dependencies. `sw.js` keeps it working offline.
Prices come from gold-api.com and open.er-api.com. Font: Lexend (SIL Open Font License).

Zakat figures are a calculation aid, not a fatwa.
