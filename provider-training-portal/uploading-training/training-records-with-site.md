# Training Records with Site

Use the **Provider Training Completion Attestation** form for one site. It adds or updates the site, each provider on its roster, and the dates they completed each training.

### 1. Download the Form

On the Upload page, click on "Training records with site", then "Download the attestation form". It has two tabs: **Site Info** and **Provider Info**.

### 2. Fill In Site Info

Fill in column B. These fields are required:

* Address
* City
* Zip Code
* County
* Site Phone
* Site Tax ID

Also fill in the health plan that facilitated the training.

{% hint style="warning" %}
The portal finds an existing site by its Site NPI, or by its Site Tax ID if there's no NPI. If it finds one, it updates it. Otherwise it adds a new site.

* **Always fill in the Site NPI** for a clinic group with several locations under one Tax ID. Without it, the form can update a different location that shares the Tax ID.
* **Blank cells clear the site's current values.** Fill in every field you want to keep, such as Suite, Site Fax, the contact details and the DHCS Site ID.
{% endhint %}

### 3. Fill In Provider Info

Add one row per provider, starting on row 3. Row 2 explains the columns.

* Enter each provider's 10-digit NPI.
* A provider who isn't in the portal yet also needs a first and last name in Provider Name.
* Enter the date each training was completed. Leave a date blank if it wasn't completed.

{% hint style="warning" %}
Staff without an NPI (entered as "NA") can't be saved yet, because the portal tracks training by NPI. These rows are listed after the upload.
{% endhint %}

### 4. Upload the Form

1. Click on "Choose the completed attestation form (.xlsx)" and pick your file.
2. If the form doesn't say which health plan facilitated the training, type it in **Health plan** (for example, IEHP). This is optional.
3. Click on "Upload site and providers".

The message at the top of the page says whether the site was added or updated, how many providers were added and updated, and how much training was imported or already recorded.

<figure><img src="../.gitbook/assets/ptp-upload-site.png" alt="The Training records with site tab"><figcaption></figcaption></figure>

If some rows need attention, see [Rows That Were Not Imported](rows-that-were-not-imported.md).
