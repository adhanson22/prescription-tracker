# My Medication Manager — V3 synthetic demonstration

V3 supports fictional SMART/Epic patient imports and independent same-browser medication schedules. GitHub Pages publishing and the V2 branch are unchanged by these edits. Test the intended branch and registered redirect URL before the presentation.

## Demo access and persistence

- Open the V3 app and choose **Sign in**. The welcome screen has no patient dropdown or simulated password.
- Select **SMART Health IT**, **Epic MyChart**, or **Use a custom SMART sandbox patient** (paste a SMART R4 simulator FHIR Base URL). Choose the fictional patient in the sandbox's authorization flow. The app opens that patient's medication calendar after a successful authorized import.
- The first authorized patient establishes a local synthetic demo identity. Returning through an exactly matching previously saved source and patient ID restores the associated saved schedule; a newly created patient ID after a sandbox purge is treated as a separate demo identity. Matching names alone do not merge accounts.
- Use **Link / refresh additional EHR** to connect a second source. Confirm the matching fictional patient and full date of birth. The app rejects mismatched identities and medication subjects.
- Review current instructions and confirm the medication schedule. Check **Save schedule to this browser** in the calendar or Alert Center to save the fictional medication snapshots, schedule, local review choices, discrepancies, dose history and preferences. No application password or EHR access token is intentionally persisted in this saved setup.
- After signing out, choose **Sign in → Return to a saved schedule → Open saved schedule** to reopen the selected locally saved profile without repeating EHR authorization. Earlier V3 saved profiles remain compatible. Re-enable reminders in Alert Center. Browser notifications need permission.
- Keep the page open for demo alerts; the **Lock screen** hides health details without stopping the timer and is not secure authentication. A supported browser notification can reopen the calendar and, for a matching scheduled occurrence, open the dose-recording form. The user must explicitly save the actual dose. Sign-out or closing the page stops the timer.
- Each imported prescription retains its source and import date. Successful refreshes compare records against the prior saved setup and hold affected choices for review; an updated review snapshot survives reopening the account. Failed connections leave previous saved snapshots available.
- Non-medication clinical results are not persisted. Reauthorize to refresh clinical information or generate a SMART Health Link. A fresh multi-source summary may require refreshing both sources.
- **Forget selected demo setup** deletes only that fictional profile's saved browser data. V3 uses different storage keys from V2.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Welcome and EHR selection, local calendar, medication review, connection management and SMART OAuth redirect target. |
| `launch.html` | Existing standalone SMART on FHIR authorization. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves static files as-is on GitHub Pages. |

## Deployment and test plan

The existing Epic client and relative `index.html` redirect URI are unchanged. A separate staging URL must be registered with Epic before testing the Epic authorization callback there. See [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) and [GitHub Pages configuration](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

1. Select Sign in, choose a sandbox and authorize a fictional patient. Verify that the correct calendar opens. Test a custom SMART FHIR Base URL separately.
2. Confirm a schedule, opt in to saving on this browser, sign out, and reopen the same saved profile without EHR sign-in. Verify the calendar and dose history; enable reminders again if desired.
3. Connect a different fictional patient and verify its calendar is separate. Reauthorize a previously saved patient and verify its existing setup is restored.
4. Try connecting a mismatched sandbox patient; confirm no unrelated records are attached.
5. Refresh a changed prescription or introduce an overlap; verify affected reminders are held while unrelated confirmed schedules remain available.
6. Sign out and reopen after a changed import; verify the earlier schedule does not silently reactivate.
7. Test the privacy screen, notification permission and sign-out behavior.

## Limitations

This is an educational prototype for synthetic sandbox data only. There is no genuine app-account authentication, private server database, guaranteed background notification delivery, or production identity verification. Browser storage is not secure clinical storage and anyone with access to the browser may be able to view the saved demo data. Alerts depend on the open page and browser/device permissions. This is not a dosing or emergency alert service. The selected summary and public [SMART Health Link demonstration service](https://api.vaxx.link) are for fictional data only; do not share real patient information. No claim of HIPAA compliance or complete IPS conformance is made.
