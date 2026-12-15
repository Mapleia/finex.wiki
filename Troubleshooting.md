## A statement says "Doesn't add up"

finex checks every transaction against the opening and closing balances the bank printed. A mismatch usually means a page is missing from the PDF, or the file isn't the statement you meant. Download it again from your bank. If you're sure it's right, **Commit anyway** keeps it with the problem on record.

## A file says "Not supported"

finex doesn't recognise the bank or format. Check [[Supported statements]]: for some banks, only one download format works (RBC chequing, for example, needs the QBO download).

## A wallet says "Missing statements"

There's a gap between two statements for that wallet. Add the missing months on **Files**. If a statement really is unavailable, the wallet screen lets you mark it so.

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
