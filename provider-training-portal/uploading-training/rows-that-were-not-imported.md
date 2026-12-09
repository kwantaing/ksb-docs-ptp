# Rows That Were Not Imported

When some rows in an upload can't be saved, a window titled **Rows that were not imported** opens after the upload. It lists each row's number in your file, the NPI, the training, the date and the reason. Up to 100 rows are listed, followed by a count of any more.

The rest of the file is saved.

<figure><img src="../.gitbook/assets/ptp-rows-not-imported.png" alt="The Rows that were not imported window"><figcaption></figcaption></figure>

### Common Reasons

| Reason | What to do |
| --- | --- |
| Provider NPI is missing / NPI must be 10 digits | Enter the provider's 10-digit NPI |
| No provider with NPI … | Add First Name and Last Name to the row, and check "Add providers that aren't in the portal yet" |
| New provider … needs a first and last name | Fill in Provider Name on the attestation form |
| Staff without an NPI ("NA") can't be saved yet | The portal tracks training by NPI. Leave these staff off until they have one |
| Unknown training type … | Use DEI, EPSDT, CHDP, OB-CPSP or Doula Services |
| … is not a date / Training date is missing | Enter the date as a date, for example 3/14/2025 |
| Training date … is in the future / is before 1990 | Check the date |

### Fixing and Re-uploading

Fix the listed rows in your file and upload the whole file again. Rows that were already imported are skipped, so nothing is recorded twice.
