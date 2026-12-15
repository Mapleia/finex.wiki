finex can export to a budgeting app, or to one file for a spreadsheet.

## To a budgeting app

1. In **Settings › Export**, choose your app next to **Export files for**: Spendee or YNAB.
2. On **Wallets**, click **Export** on a wallet that's ready, and save the CSV.
3. finex shows the wallet's **starting amount** when it knows it. Set it as the starting balance in your app before you import, so the balance there matches the bank.
4. Import the file in your app. finex lists the steps for the app you chose.
5. Back in finex, click **I imported it into Spendee** (or **YNAB**). finex then leaves those transactions out of the wallet's next file, so nothing is imported twice.

| | Spendee | YNAB |
|---|---|---|
| Categories | Yes | No, set them in YNAB |
| Labels | Yes | No |
| Every transaction needs a category before export | Yes | No |

## To a spreadsheet

On **Wallets**, click **Export all for a spreadsheet**. You get one CSV with every transaction from every account, which opens in Excel or Google Sheets. Its columns are Date, Account, Wallet, Description, Category, Labels, Amount, Currency, Transfer with, Checked and Note.

It's a full copy each time, and it doesn't mark anything as exported, so you can save it as often as you like.

## Moving to another app, or starting your budget again

1. In **Settings › Export**, choose the new app.
2. Click **Reset export history**. finex saves a backup, then forgets that anything was exported.
3. Export each wallet again. The files start from your first transaction.

Import them into an empty budget. If the app already has those transactions, they may appear twice.

## Your app isn't listed?

Open an issue on [GitHub Issues](https://github.com/Mapleia/finex/issues) with the app's name and a link to its import instructions, or add the format yourself: see [CONTRIBUTING.md](https://github.com/Mapleia/finex/blob/main/CONTRIBUTING.md). Until then, you can rework the spreadsheet file into the layout your app needs.
