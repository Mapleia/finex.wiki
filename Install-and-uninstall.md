## Install

1. Download `finex-<version>.msi` from the [Releases](https://github.com/Mapleia/finex/releases) page.
2. Run it. finex isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.
3. Choose where to install finex. The default is `%LOCALAPPDATA%\Programs\finex`; you can pick another drive.
4. Choose where finex keeps its data: the ledger, backups and logs. The default is a `data` folder inside the install folder.

finex installs for your Windows account only, so there's no administrator prompt. It includes `pdftotext`, the tool it uses to read PDF statements.

**Both folders are fixed once chosen.** There's no setting to move them later. To see the data folder, open **Settings** and click **Open data folder**.

## Upgrade

Run the newer MSI. It skips the folder questions, installs into the same folder and keeps all your data. A newer version may change your ledger so older versions can't open it, as v0.3.0 does. To be able to go back, close finex and copy `finex.db` (and `finex.db-wal`, if it's there) first.

## Uninstall

Uninstall from Windows **Settings › Apps**.

**Uninstalling deletes finex's ledger, backups, logs and WebView data in the data folder.** Export what you need, or copy `finex.db` somewhere safe, first. finex deletes only its own files: anything else you keep in the data folder stays, and the folder itself is removed only if it's then empty.
