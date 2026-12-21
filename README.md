# My Medication Manager — V3 synthetic demonstration

V3 is a development branch for independent fictional patient profiles and same-browser medication schedules. **V2 remains the deployed HL7 presentation version.** Do not switch GitHub Pages to V3 until a staging deployment and end-to-end testing have been completed.

## Demo access and persistence

- Open `index.html`, select one of the listed fictional patients, and use the prefilled demo access code. This is a simulated account selector, **not authentication**.
- A new profile opens an empty medication calendar. Check the optional saving box to retain the fictional setup on the current browser, or enable saving later in My Medications.
- Select **Connect a health record** to authorize the corresponding test patient through SMART Health IT or Epic MyChart. Confirm the source patient ID and full date of birth. The app rejects mismatched profile names/records and mismatched medication subjects. Never use real patient data.
- Confirm current medication instructions before scheduling. Sign out and reopen the same demo profile to restore eligible schedules and dose history without repeating EHR authorization. Re-enable reminders in Alert Center.
- Each imported prescription retains its source and import date. Successful refreshes compare records against the prior saved setup and hold affected choices for review; an updated review snapshot survives reopening the account. Failed connections leave the previous saved snapshot available.
- Non-medication EHR results are not persisted. To refresh clinical information or generate a SMART Health Link, authorize the EHR again. A fresh multi-source summary may require refreshing both sources.
- **Forget selected demo setup** deletes that fictional profile's saved browser data only. V3 uses different storage keys from V2.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Demo profile selector, local calendar, medication review, connection management and SMART OAuth redirect target. |
| `launch.html` | Existing standalone SMART on FHIR authorization. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves static files as-is on GitHub Pages. |

## Deployment and test plan

The existing Epic client and relative `index.html` redirect URI are unchanged. A separate staging URL must be registered with Epic before testing the Epic authorization callback there. See [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) and [GitHub Pages configuration](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

1. Open a demo profile with saving enabled; manually add a synthetic medication or connect a matching sandbox patient.
2. Confirm a schedule, sign out, and reopen the same profile without EHR sign-in. Verify the calendar and dose history; enable reminders again if desired.
3. Open a different demo profile and verify its calendar is separate.
4. Try connecting a mismatched sandbox patient; confirm no unrelated records are attached.
5. Refresh a changed prescription or introduce an overlap; verify affected reminders are held while unrelated confirmed schedules remain available.
6. Sign out and reopen after a changed import; verify the earlier schedule does not silently reactivate.
7. Test the privacy screen, notification permission and sign-out behavior.

## Limitations

This is an educational prototype for synthetic sandbox data only. There is no genuine app-account authentication, private server database, guaranteed background notification delivery, or production identity verification. Browser storage is not secure clinical storage and anyone with access to the browser may be able to view the saved demo data. Alerts depend on the open page and browser/device permissions. This is not a dosing or emergency alert service. The selected summary and public [SMART Health Link demonstration service](https://api.vaxx.link) are for fictional data only; do not share real patient information. No claim of HIPAA compliance or complete IPS conformance is made.
