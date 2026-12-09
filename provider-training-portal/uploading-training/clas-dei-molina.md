# CLAS/DEI (Molina)

This choice is for Molina CLAS training files. Only Molina and KSB users see it.

### 1. Fill In the CLAS Upload Tool

1. On the Upload page, click on "CLAS/DEI", then "Download the CLAS Upload Tool".
2. Fill in one row per provider on the **Training_Data** sheet.
3. Save the file as .xlsx.

### 2. Upload the File

1. Click on "Choose a CLAS training file (.xlsx)" and pick your file.
2. Click on "Upload CLAS training".

<figure><img src="../.gitbook/assets/ptp-upload-clas.png" alt="The CLAS/DEI tab"><figcaption></figcaption></figure>

### What Happens to Each Row

Every CLAS row is recorded as **DEI** training. If the file has no MCP, the portal uses **Molina**. Records from this upload show "Molina_CLAS" as Uploaded By.

* **Imported directly:** a provider with a valid NPI. Several rows for the same NPI and name are imported as separate dates.
* **Staged for review:**
  * Rows that share a Group IPA NPI with at least one other row.
  * The same Provider NPI on rows with different names.
  * An individual whose NPI matches a Group IPA NPI in the file.
  * An NPI that isn't a valid 10-digit number.
* **Ignored as a duplicate:**
  * A DEI date within one day of a date the provider already has.
  * The same NPI twice in one file within one day.
  * A group member who is already in the group, when the group has DEI on or after their date.

The message at the top of the page gives the counts, for example: *CLAS Import complete: 40 providers imported, 6 rows staged for review, 2 duplicate training rows ignored.*

To review the staged rows, click on "Review staged providers". See [Reviewing Staged Providers](reviewing-staged-providers.md).

{% hint style="info" %}
Uploading the same group file again doesn't add the same group members twice.
{% endhint %}
