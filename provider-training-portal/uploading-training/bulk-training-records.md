# Bulk Training Records

Use this to add completed training for many providers at once, in any training type: DEI, EPSDT, CHDP, OB-CPSP or Doula Services. No site information is needed.

### 1. Prepare the File

On the Upload page, click on "Bulk training records", then "Download the bulk template". You can also use your own spreadsheet. The portal finds the columns by their header names, so the column order doesn't matter.

Use either layout.

**One row per training**

| Provider NPI | Training Type | Training Date |
| --- | --- | --- |
| 1234567890 | EPSDT | 3/14/2025 |
| 1234567890 | DEI | 1/2/2024 |

**One column per training type**

| Provider NPI | DEI Training Date | EPSDT Date |
| --- | --- | --- |
| 1234567890 | 1/2/2024 | 3/14/2025 |

Optional columns: First Name, Last Name, MCP, Facility Type, or an MCP for one training type, such as "DEI MCP".

### 2. Upload the File

1. Click on "Choose a training file (.xlsx)" and pick your file.
2. In **MCP for rows that don't have one**, type the health plan to use when a row has no MCP (for example, IEHP). This is optional.
3. Leave **Add providers that aren't in the portal yet** checked to create a provider for any NPI the portal doesn't have. These rows need First Name and Last Name. Uncheck it to skip unknown NPIs instead.
4. Click on "Upload training records".

The message at the top of the page says how many rows were imported, already recorded and not imported, and how many new providers were added.

<figure><img src="../.gitbook/assets/ptp-upload-bulk.png" alt="The Bulk training records tab"><figcaption></figcaption></figure>

### Rules for Each Row

A row is not imported if:

* The Provider NPI is missing, isn't 10 digits, or is a placeholder such as "NA" or "TBD".
* The training type is missing or isn't one the portal tracks.
* The training date is missing, isn't a date, is in the future, or is before 1990.
* The NPI isn't in the portal and the row can't create a provider.

A row for training the provider already has on that date is skipped and counted as "already recorded".

These rows are listed after the upload. See [Rows That Were Not Imported](rows-that-were-not-imported.md).
