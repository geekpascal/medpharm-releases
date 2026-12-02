# MedPharm

Downloads for **MedPharm**, a pharmacy point-of-sale and inventory app for Windows.

This repository holds no source code. It hosts the release files and the update feed (`latest.json`) that MedPharm checks for new versions.

**[⬇ Download the latest version](https://github.com/geekpascal/medpharm-releases/releases/latest)**

## What MedPharm does

- **Point of sale.** Find products by name or barcode, change quantities in the cart, take a discount off the total, and sell at retail or wholesale prices.
- **Receipts.** Print on thermal or A4 paper, and look up past receipts.
- **Inventory.** Sort products into categories and restock them. Add or restock many products at once from a CSV file.
- **Expiry tracking.** Stock is kept in batches by expiry date, and the till sells the batch that expires first. The Expiry Alerts page marks products as Expired, Critical, Warning or Notice.
- **Low stock alerts.** Set a threshold for each product. The Low Stock page lists every product below it.
- **Sales reports.** Charts, period comparisons and top products, with a PDF download.
- **Built-in updates.** New versions download in the background, and a restart installs them.

## Installing

Each release has two files:

| File | Use it for |
|---|---|
| `MedPharm-Setup-<version>.exe` | **New installs (recommended).** A setup wizard that adds Desktop and Start Menu shortcuts. Everything is included, so there is nothing else to download. |
| `MedPharm-Windows.zip` | A portable copy that you unzip and run. The in-app updater also downloads this file. |

1. Open the [latest release](https://github.com/geekpascal/medpharm-releases/releases/latest).
2. Under **Assets**, download `MedPharm-Setup-<version>.exe` and run it.
3. Open MedPharm from the Desktop or the Start Menu.

## Updating

1. In MedPharm, go to **Settings → Updates** and click **Check for updates**.
2. If there is a new version, it downloads in the background. A banner at the bottom shows the progress.
3. Click **Restart & install**.

The manifest URL in **Settings → Updates** must point to this repository's update feed:

```
https://raw.githubusercontent.com/geekpascal/medpharm-releases/main/latest.json
```

> [!IMPORTANT]
> **Keep your `instance/` folder.** It holds your shop's data. If you ever update by hand from the zip, keep your existing `instance/` folder. Do not delete or replace it.

### If an update fails

Some old versions, such as v1.3.4, cannot update themselves because of an SSL certificate error. To fix this, download `MedPharm-Windows.zip` from the [latest release](https://github.com/geekpascal/medpharm-releases/releases/latest) and install it by hand once. Keep your `instance/` folder. After that, **Check for updates** works again.

## Publishing a new release

For maintainers:

1. Create a GitHub release with the tag `vX.Y.Z` and the name `MedPharm vX.Y.Z`. Attach both `MedPharm-Setup-X.Y.Z.exe` and `MedPharm-Windows.zip`.
2. Then, update `latest.json` on `main`:

   ```json
   {
     "version": "X.Y.Z",
     "notes": "One line on what's new.",
     "url": "https://github.com/geekpascal/medpharm-releases/releases/download/vX.Y.Z/MedPharm-Windows.zip",
     "sha256": "<SHA-256 of MedPharm-Windows.zip>"
   }
   ```

   To get the checksum, run `certutil -hashfile MedPharm-Windows.zip SHA256` on Windows or `shasum -a 256 MedPharm-Windows.zip` on macOS.

Publish the release before you change `latest.json`. Installed copies start to download from `url` as soon as the feed changes.
