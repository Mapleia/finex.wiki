The finex window has five screens: **Files**, **Transfers**, **Categorize**, **Wallets** and **Settings**. It opens on Wallets. finex is light or dark to match Windows; to choose yourself, use **Theme** in **Settings › App**.

## 1. Add your wallets

A wallet in finex is one bank account, matching one wallet or account in your budgeting app. Add them on the **Wallets** screen with **Add wallet**, or let finex suggest one: on **Files**, a statement for an account finex doesn't know yet offers **New wallet from this statement**.

## 2. Add statements

On **Files**, add the statements you downloaded from your bank. A `.zip` of statements works too. For each file finex shows a status:

- **Balanced:** every transaction adds up to the balances the bank printed. Click **Commit** to keep it.
- **Doesn't add up:** something is off, often a missing page or the wrong file. You can still **Commit anyway**; the problem stays on record until you deal with it.
- **Duplicate**, **Not supported** or **Refused:** finex won't store it. The card says why.

Committed the wrong file? Open the wallet on **Wallets** and click **Remove** on the statement. See [[Troubleshooting]].

If the wallet already has some of a statement's transactions, the card says how many. If it has all of them, committing would add an empty statement, so the card warns you. **Open statement** shows the original file in your PDF viewer or spreadsheet program, on the card and on the statement in its wallet. A file inside a zip opens with the zip selected in Explorer. Statements committed before v0.3.0 have no button.

### Let finex pick them up

Save your statements into one folder and finex adds them for you. In **Settings › App**, under **Statement folder**, click **Choose folder**. finex looks in the folder while it's open, and at start.

- Files already in the folder when you choose it wait on **Files** for you to commit them.
- A statement saved later is committed on its own only when everything checks out: it belongs to exactly one wallet, it gives its dates, the bank printed opening and closing balances and the transactions add up to them, its dates don't overlap a statement you already have or another file waiting on **Files**, and it has at least one new transaction. Otherwise it waits on **Files**, and the card says why.
- RBC chequing (QBO), Wealthsimple activities, and single-transaction files from banks that print a running balance (Simplii chequing, Wise, Wealthsimple cash), always wait for a click, because their balances can't be checked.
- A statement with no transactions waits for a click, except an RBC savings month that says there was no activity and opens on the wallet's last closing balance.
- Each time finex adds files from the folder it shows one message, and marks what it committed with **Added automatically**. **Remove** undoes it until the transactions are exported.
- To commit nothing by itself, turn off **Commit statements that pass every check**. **Stop using this folder** ends it.

finex never changes the files in your folder.

## 3. Pair transfers

Money moved between your own accounts (paying a credit card from chequing, say) appears on both statements. On **Transfers**, confirm these pairs so they count as transfers, not spending.

## 4. Categorize

On **Categorize**, give each transaction a category. YNAB doesn't import categories, so if you use YNAB you can skip this step. Rules apply a category to every matching description, and finex suggests rules from the words your categorized transactions share.

## 5. Export

On **Wallets**, each wallet shows whether it's ready. **Missing statements** means a gap between statements; **Uncategorized** means some transactions have no category yet.

Choose your budgeting app in **Settings › Export**, then click **Export** on each wallet that's ready. Only want a spreadsheet? Click **Export all for a spreadsheet** instead.

[[Exporting]] covers both, step by step.
