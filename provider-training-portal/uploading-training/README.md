# Uploading Training

Only Level 1 (Admin) users can upload. Click on "Upload" in the menu, then choose what you're uploading:

| Choice | Use it for | Template |
| --- | --- | --- |
| [Training records with site](training-records-with-site.md) | One site, its providers, and the trainings they completed | Provider Training Completion Attestation form |
| [Bulk training records](bulk-training-records.md) | Completed training for many providers at once, in any training type. No site information needed | Bulk template, or your own spreadsheet |
| [CLAS/DEI](clas-dei-molina.md) | Molina CLAS training files. Shown to Molina and KSB users only | CLAS Upload Tool |

<figure><img src="../.gitbook/assets/ptp-upload.png" alt="The Upload page with the three choices"><figcaption></figcaption></figure>

Every upload must be an Excel workbook (.xlsx). The "Upload" button turns on once you've chosen a file.

### What an Upload Changes

* **Training is only ever added.** Training already in the portal is never changed or removed. A completion that's already recorded is skipped and counted as "already recorded".
* **Provider and site details can be updated.** The attestation form updates the site and its providers with the values in the file. For providers, blank cells keep what the portal already has. For the site, a blank cell clears that field. See [Training Records with Site](training-records-with-site.md).
* **What counts as already recorded:** the same provider, training type and training date. The MCP doesn't matter. CLAS uploads also treat a date one day either side as the same training.

### If You Use the Wrong Choice

The portal checks the file before saving anything. If you upload an attestation form under "Bulk training records", for example, it tells you which choice to use instead. Nothing is saved, so just upload it again under the right one.

### After the Upload

A message at the top of the page says what was saved. If some rows couldn't be saved, a window lists them with the reason. See [Rows That Were Not Imported](rows-that-were-not-imported.md).
