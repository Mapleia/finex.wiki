## A statement says "Doesn't add up"

finex checks every transaction against the opening and closing balances the bank printed. A mismatch usually means a page is missing from the PDF, or the file isn't the statement you meant. Download it again from your bank. If you're sure it's right, **Commit anyway** keeps it with the problem on record.

## A file says "Not supported"

finex doesn't recognise the bank or format. Check [[Supported statements]]: for some banks, only one download format works (Wise, for example, needs the CSV).

## A wallet says "Missing statements"

There's a gap between two statements for that wallet. Add the missing months on **Files**. If a statement really is unavailable, the wallet screen lets you mark it so.

## A statement from my folder is waiting instead of being added

The card says why, after **Waiting for you**. finex commits by itself only when nothing is left for you to judge. Common reasons are dates that overlap a statement the wallet already has or another file waiting on **Files**, or balances that don't add up. RBC chequing (QBO), Wealthsimple activities, and single-transaction files from banks that print a running balance (Simplii chequing, Wise, Wealthsimple cash), always wait for a click, because their balances can't be checked. Files that were already in the folder when you chose it wait too, and so does every file when **Commit statements that pass every check** is off. When nothing else holds such a file back, its card says that every check passed. Check the card, then click **Commit**.

## A file in my folder didn't show up

finex skips a file whose contents are already in a wallet or on the Files list, without making a card. That is the most likely reason. finex looks only at the top of the folder, not at subfolders, and only at `.pdf`, `.csv`, `.qbo`, `.xlsx` and `.zip` files. It waits until a file stops changing, so a download still in progress is left alone for a few seconds. A file that finex doesn't recognise gets no card; **Files** says how many there are, and opening that line lists their names. finex tries them again each time it starts. In a zip with other statements finex does recognise, one it doesn't recognise gets a **Not supported** card instead. A file that finex has picked up once is not picked up again after you discard or remove it. Add it by hand on **Files** if you want it back.

## "The statement folder can't be found"

The folder was moved, renamed or sits on a drive that isn't connected. finex keeps looking, so it carries on once the folder is back. Or choose another folder in **Settings › App**.

## A card says all its rows are already in the wallet

The wallet already has every transaction in that file, usually because the bank's download was repeated with other dates. Committing would add an empty statement, so you can skip it and click **Discard**.

## A file is refused because of another format

The wallet already has those days from another kind of file, such as a QBO download when you're adding a PDF. Both list the same transactions, so adding both would count them twice. To switch, click **Remove** on the old statement in its wallet first.

## A file is refused as "already imported"

The wallet already has that statement, usually because you downloaded it from the bank twice. You don't need the second copy.

## I committed the wrong file, or want to import one again

Open the wallet on **Wallets** and click **Remove** on the statement. finex saves a backup, then removes everything that came from that file. Categories you set by hand on those transactions are lost.

- finex won't remove a file if any of its transactions are already exported or in a saved export.
- If a later statement repeats a transaction, finex keeps it only with the first one. Removing the first file removes that transaction until you import the file again.
- If the wallet has been exported before, finex may refuse to import an older statement again, because the starting amount already includes it.

## "The data folder … can't be opened" when finex starts

finex keeps its ledger in the data folder you chose at install, and it won't start without it, so it never quietly begins an empty ledger somewhere else. Check that the drive is connected, or restore the folder, then start finex again.

## Windows says "Windows protected your PC"

finex isn't code-signed. Choose **More info**, then **Run anyway**.

## Reporting a problem

Open an issue on [GitHub Issues](https://github.com/Mapleia/finex/issues).

**Never attach real statements or screenshots of them.** They hold your account numbers, names and transactions. Instead, describe:

- the bank and statement type;
- what finex showed (the status, or the exact error text);
- your finex version (in the Releases list, or the MSI's file name).

If an example helps, use made-up amounts and descriptions.

Turning on the **debug log** in **Settings** can help, but read the log before sharing any of it: remove anything personal.
