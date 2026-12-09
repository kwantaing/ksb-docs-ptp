# Reviewing Staged Providers

When a [CLAS/DEI upload](clas-dei-molina.md) can't import a row on its own, it stages the row here for review. Open this page from the CLAS/DEI tab on the Upload page by clicking on "Review staged providers".

"No staged providers to review." means there's nothing waiting.

<figure><img src="../.gitbook/assets/ptp-staged-providers.png" alt="Staged Providers"><figcaption></figcaption></figure>

The page has up to four sections.

### Invalid NPI Format

The NPI isn't a valid 10-digit number.

1. Correct the NPI and click on "Save NPI". You can also correct the name and click on "Save".
2. Click on "Confirm Provider" to import the provider.

### NPI Conflict

An individual provider's NPI matches a Group IPA's NPI. For each row, choose one:

* **Add to Group:** add the provider as a member of that group.
* **Confirm Individual:** import them as an individual provider.
* **Delete:** remove the staged row.

### Duplicate NPIs

Several individual providers share the same Provider NPI. Confirming creates one group provider with those people as members.

1. Check the **Group Name** and click on "Save Name" if you change it.
2. Check each member's name and specialty. Click on "Save" after a change, or on "X" to remove someone from the group.
3. Click on "Confirm Group".

### Group IPA

Several providers share a Group IPA NPI. Review the group the same way as Duplicate NPIs, then click on "Confirm Group".

{% hint style="warning" %}
Confirming a group records **one** DEI date for the whole group: the latest date of any member. Members' own dates aren't kept, so the group can show as Current while some members trained earlier.
{% endhint %}

Each Delete and Confirm asks you to confirm first. After confirming, the provider or group appears in [Lookup](../frequently-asked-questions/how-do-i-look-up-a-provider.md).
