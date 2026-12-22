# My Medication Manager — V2

A patient-facing SMART on FHIR application designed to help individuals organize medications from multiple healthcare organizations, identify potential medication discrepancies, manage personalized medication reminders, and share selected health information with healthcare professionals. Patients can also record medications and supplements that may not appear in their connected health records.

The central focus is **medication reconciliation** and **Kill the Clipboard**: patients can compare EHR prescription records with reported use, flag potential discrepancies, and share selected information through a SMART Health Link QR code instead of repeatedly transcribing it.

The application is a browser-based prototype hosted on GitHub Pages. It uses FHIR R4 and SMART on FHIR to connect to the SMART Health IT and Epic MyChart sandboxes. The current version uses **synthetic patient data only** and is not intended for clinical decision-making, dosing recommendations, or emergency alerts.

- **Application:** [My Medication Manager](https://adhanson22.github.io/prescription-tracker/)
- **Source code and README:** [Medication-Tracker-V2 branch](https://github.com/adhanson22/prescription-tracker/tree/Medication-Tracker-V2)
- **Original starter application:** [samoanGuy7/Smart-App](https://github.com/samoanGuy7/Smart-App)
- **Developer:** Adrienne Hanson

## Launch instructions

| Item | Configuration |
| --- | --- |
| First URL to open | [https://adhanson22.github.io/prescription-tracker/](https://adhanson22.github.io/prescription-tracker/) |
| Supported sandboxes | SMART Health IT R4 and Epic MyChart FHIR R4 |
| Launch mode | Patient standalone launch (SMART simulator launch type 3) |
| Public settings to enter | None for the preconfigured SMART Health IT and Epic connections. A custom SMART patient requires the simulator's FHIR Base URL; Epic requires access to an authorized synthetic test account. Configuration is described in Requirement 3. |
| Suggested synthetic patients | Any available SMART Health IT R4 synthetic patient; Camila Maria Lopez may be used to demonstrate the optional two-source scenario when corresponding records and authorized sandbox access are available. |

There are two supported sandbox environments and three connection options. The custom SMART connection uses the SMART Health IT R4 simulator; it is not a third sandbox.

### Option 1 — SMART Health IT sandbox (recommended reviewer launch)

1. Open the application URL in a modern browser with JavaScript enabled.
2. On the welcome screen, select **Sign in**, then **Connect SMART Health IT sandbox**.
3. On **Patient Login**, select an available synthetic patient and select **Login**. The simulator provides demo sign-in; no personal login credentials are needed. Mr. Bret Abdul Hayes is one previously tested example; reviewers may choose another synthetic patient.
4. Review permissions on **Authorize App Launch**, then select **Approve**.
5. The browser returns to the application. A successful connection displays the patient's name, the source, an import status and a returned prescription count, and opens **Today's Schedule**. Select **Continue** to open **My Medications** and review the imported prescriptions, potential reconciliation concerns and reminder options.
6. In **My Medications**, inspect active and past imported prescriptions, when available. Expand a medication to see its recorded information and review options.
7. Open **My Health Information – SMART Health Link**. Select **Imported prescriptions**, **Height**, and **Weight**, or other available clinical categories, then **Refresh preview**. The returned records appear under Selected health information. The default measurement history is the last five per measurement type; prescriptions are not restricted by that setting.

Patient records and counts can vary. A calendar with no reminders initially is expected until eligible medication instructions are reviewed and confirmed.

### Option 2 — Epic MyChart sandbox

1. From the welcome screen, select **Sign in**, then **Connect Epic MyChart sandbox**.
2. Sign in to Epic using an authorized synthetic test account. The MyChart authorization screen lists the application as **Personal Health & Medication Manager**, offered by A.F. Winter Group LLC, the developer’s own company. Review the third-party privacy disclosure and select **Continue** to proceed with authorization or **Deny access** to decline. Do not use a real patient account or publish test account passwords.
3. After returning to the app, verify that the Epic source and prescription count appear. Other clinical categories may be incomplete or unavailable; inspect **My Connected Health Records** for details.
4. Continue to My Medications or My Health Information as in Option 1.

### Option 3 — Custom SMART Health IT sandbox patient

Reviewers may select any available synthetic patient through the standard SMART Health IT connection (Option 1). Use the custom connection when you want to select or configure a specific fictional patient using the SMART Launcher.

1. From the application welcome screen, select **Sign in**, then expand **Connect custom SMART sandbox patient**.
2. Select **Open SMART Health IT Launcher** above the FHIR Base URL field, or open the [SMART Health IT Launcher](https://launch.smarthealthit.org/) directly. The launcher opens in a new tab.
3. Choose FHIR R4 and Patient Standalone Launch. Select or configure a synthetic patient, then copy the simulator's **Server's FHIR Base URL**.
4. Return to My Medication Manager, paste the FHIR Base URL and select **Connect**.
5. Complete sandbox authorization. Confirm that the imported source, patient name and returned prescription count match the intended fictional record.

The same launcher link is available in **My Connected Health Records** when adding another record for the same fictional patient.

### Optional two-source medication reconciliation scenario

This optional scenario uses independently established records for the same fictional person, such as Camila Maria Lopez. It requires authorized access to the Epic record and the corresponding custom SMART FHIR Base URL. Option 1 does not require either.

1. Import the Epic synthetic patient using Option 2 (or begin with the corresponding SMART patient).
2. Open **My Connected Health Records**, or select **Connect another health record**.
3. To add the corresponding custom SMART patient, use **Open SMART Health IT Launcher** if you need to obtain its simulator FHIR Base URL. Paste the URL in **Custom SMART patient FHIR Base URL** and select **Connect custom SMART patient**. If starting with SMART, select the Epic connection instead.
4. Authorize the second source. Confirm linkage only after independently establishing that both records represent the same fictional person. The app requires matching normalized names and full dates of birth and explicit confirmation; mismatches are blocked.
5. A successful combined import displays both source labels and returned prescription counts. In My Medications, review the individual source prescriptions, potential overlaps and differences between EHR statuses and patient-reported use. Earlier imports are temporary snapshots, not simultaneous live EHR connections.

### Explore the application's medication management and sharing features

After completing any supported launch option, reviewers can explore the following workflows using synthetic patient data. Not every synthetic record will contain all categories of information or potential medication discrepancies.

| Feature | Instructions | Expected result |
| --- | --- | --- |
| Review imported medications | Open **My Medications** and expand an active or past prescription. | View the source EHR, original prescription information, recorded status and instructions where available. |
| Confirm current medication use | Review whether the fictional patient takes each prescription, selecting Yes/Taking, No/Not taking or Unsure as applicable. | The patient's reported use is distinguished from the original EHR prescription status. |
| Review and report discrepancies | Review flagged potential reconciliation concerns, or select **Report a discrepancy** under an appropriate prescription. Choose the applicable issue, enter fictional notes if desired, and select **Save local discrepancy**. | The concern is documented locally and can be summarized in the selected shared health information. The original EHR order remains unchanged. |
| Prepare provider communication | Select **Contact my healthcare provider (demo)** and review the intended recipient and draft. | A local draft is available for review. **No message is sent.** The patient must contact the provider independently using a verified recipient and approved communication channel. |
| Add medications and supplements | Select **+ Add Medication** and enter a fictional prescription, over-the-counter medication or supplement. | The entry appears as patient-reported information, distinguished from imported EHR prescriptions. |
| Schedule medication reminders | For an eligible prescription or self-reported medication, confirm the current fictional instructions and configure a supported frequency and time. | Confirmed reminders appear on the medication calendar. Unresolved or ineligible records remain unscheduled. |
| View the medication calendar | Open **Today's Schedule** and switch between **Daily** and **Weekly** views. | Scheduled reminders and recorded medication activity appear in the calendar. |
| Record medication activity | For an eligible fictional occurrence, select **Record dose taken**, enter the actual administration time and save. Alternatively, use **Record missed dose** for an eligible dose not taken. | The calendar and medication history record the reported activity. Recording a missed dose does not change future reminders. |
| Configure medication alerts | Open **Alert Center**, use **Enable medication reminders**, and select **Test notification**. Grant browser notification permission if prompted. | Supported notification channels can be tested. Reminders depend on the signed-in page remaining active. |
| Save the demo medication setup | Select **Save demo schedule**, or enable the optional fictional schedule-saving setting in My Medications. | Eligible unchanged schedules, patient-reported entries, discrepancy information and dose history can be restored in the same browser after reconnecting the same synthetic patient and sources. Changes to source prescriptions may require review. |
| Review selected health information | Open **My Health Information – SMART Health Link**, choose clinical categories and a measurement history limit, and refresh the preview. | Selected records and available measurement history appear, including medication reconciliation concerns when selected. |
| Share selected health information | Select **Go to SMART Health Link QR**, then **Create health summary QR (demo)**. Confirm sharing of the selected synthetic information and identity. Scan the QR or open its displayed viewer link. | The recipient can view the selected health information without requiring the patient to transcribe available records manually. |
| Reset the demonstration | Select **Reset demo** when finished, if desired. | The fictional patient's saved local setup and history are cleared without changing original EHR records. |

All local reminder and dose-recording actions are for demonstration only and do not constitute dosing advice or clinical confirmation. The medication reconciliation and sharing workflows support, but do not replace, clinician review.

### Troubleshooting and reset

- If sign-in or import fails, follow the message shown and reconnect the source. A failed medication import does not count as a successful connection.
- If an import succeeds with limitations, open My Connected Health Records to see which searches returned warnings or could not be completed.
- Sign out before starting a different patient. **Reset demo** clears the fictional patient's saved local setup and history, not the original FHIR records.
- The [health check](https://adhanson22.github.io/prescription-tracker/health.html) checks static hosting only; it does not establish that authorization or FHIR retrieval succeeded.

## Requirement 1: Working app and clear purpose

### Who it is for

My Medication Manager is intended for patients who manage one or more medications, particularly those receiving care from multiple healthcare organizations. It supports medication organization, review of current use, reminders and communication with healthcare professionals.

### What problem it addresses

Medication reconciliation was a key issue discussed in the course. When patients receive care from different healthcare organizations, medication records can be fragmented across EHRs. A prescription listed as active may no longer reflect current use, different systems may contain potentially overlapping prescriptions, and medications prescribed elsewhere, over-the-counter products and supplements may be missing.

These discrepancies complicate medication reconciliation. Managing different reminder times adds another challenge, while new providers may repeatedly ask patients to reconstruct medication lists, allergies, conditions and other health information.

The app brings available records and patient-reported use together, highlights concerns for clinical review, supports confirmed reminders, and enables selective sharing. It supports — but does not independently complete — clinical reconciliation.

### What the user can do with it

- **Connect health records:** Import available prescription and clinical records from SMART Health IT or Epic and link separately authorized records for the same fictional patient.
- **Review and reconcile medications:** Compare original prescriptions and current-use reports (Taking, Not taking, Unsure), recognize potential duplicate or ingredient-overlap concerns, and record discrepancies for provider review. A patient may prepare a contact draft but must contact their provider directly.
- **Manage reminders:** Review instructions, confirm eligible medication reminders, choose daily/weekly calendar views, edit times when supported, and record actual or missed doses. Unresolved concerns that prevent a safe schedule remain paused.
- **Add patient-reported medications:** Record prescriptions obtained elsewhere, over-the-counter medications and supplements; indicate initiation or discontinuation dates when known, and retain local dose history.
- **Receive notifications:** Configure supported browser notifications, sounds and vibration while the signed-in page is active. Browser notifications do not reveal the patient's identity or medication name, and clicking one opens the calendar without recording administration.
- **Access medication information:** Open MedlinePlus education links when available.
- **Kill the Clipboard:** Review and select imported prescriptions, patient-reported entries, allergies, conditions, vaccination records and observations; choose which measurement history to share; generate a SMART Health Link QR code containing selected information and medication reconciliation concerns.

### What was added or improved beyond the starter app

The starter application supported patient standalone SMART authorization, a patient summary, and SMART Health Link creation. V2 extends that foundation into an interactive medication management and reconciliation workflow.

| Starter application | My Medication Manager — V2 improvements |
| --- | --- |
| Single SMART Health IT sandbox | SMART Health IT and Epic sandbox authorization; source-labelled consolidation of linked synthetic records. |
| Basic prescription summary | Expandable active, past and patient-reported medications, with original source prescription information preserved. |
| EHR-recorded prescription data | Separates EHR status from patient-reported current use and highlights possible discrepancies. |
| No dedicated reconciliation workflow | Screening for possible matching prescriptions, shared active ingredients, ended documented treatment periods and patient-reported concerns; local discrepancy documentation and a draft to prepare provider contact. |
| No medication scheduling or dose tracking | Daily and weekly confirmed-reminder calendars, supported timing adjustments, actual administration times and missed-dose history. |
| No patient-reported medication workflow | Locally entered medications and supplements, reported use dates, and optional saved synthetic medication schedules and history. |
| Basic patient summary | Patient selection of clinical categories, with last five, ten or all returned observations per measurement/test type. |
| SMART Health Link/QR | **Kill the Clipboard enhancement:** selective sharing of linked sources, imported prescriptions, patient-reported medications, potential reconciliation concerns, and record-source information. |

The key contribution is combining **medication reconciliation support, ongoing medication management and patient-directed sharing** within one workflow.

## Requirement 2: FHIR data retrieval and use

The application connects to the **SMART Health IT R4 simulator** and, optionally, the **Epic FHIR R4 sandbox**. It retrieves resources in the context of the patient selected and authorized through the SMART workflow. The application makes read-only FHIR requests; local medication changes are not written back to the EHR.

### Resources and requests

The following are example relative requests used by the application. `{id}` represents the patient ID returned in the authorized SMART context, not an independently entered patient ID.

| FHIR R4 resource   | Example request (GET)                                                                                           | How the application uses the response                                                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Patient            | `Patient/{id}` (via `client.patient.read()`)                                                                    | Patient identity and demographic display; validates the authorized patient context.                                                                       |
| MedicationRequest  | `MedicationRequest?patient={id}`                                                                                | Original prescriptions, medication names/codes, status, dosage instructions, authored date and recorded treatment dates; review and reminder eligibility. |
| AllergyIntolerance | `AllergyIntolerance?patient={id}`                                                                               | Allergy and intolerance information in the selected health summary.                                                                                       |
| Condition          | `Condition?patient={id}`; Epic adds `&category=problem-list-item`                                               | Health conditions and problem-list information.                                                                                                           |
| Immunization       | `Immunization?patient={id}`                                                                                     | Vaccination history in the health information preview and selected summary.                                                                               |
| Observation        | `Observation?patient={id}`; Epic uses separate searches with `&category=vital-signs` and `&category=laboratory` | Body measurements, vital signs, laboratory results and other returned observations; grouped measurement history.                                          |

The application does not retrieve a source MedicationStatement list or create FHIR medication orders. It creates MedicationStatement resources locally for patient-reported information when the patient elects to include it in the shared document.

### How the code uses the resources

All retrieval and processing code is in [`index.html`](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html):

- [`initializeConnection()`, lines 772–784](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L772-L784) obtains the authorized SMART client and calls `loadSummary(client)`.
- [`loadSummary()`, lines 833–845](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L833-L845) reads `client.patient.id` and `client.state.serverUrl`, reads the Patient resource and requests the five types of clinical resources. Epic uses separate vital-sign and laboratory queries.
- [`search()`, lines 914–928](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L914-L928) calls the SDK's authorized FHIR request function. It requests paginated results without flattening Bundle metadata (`pageLimit: 0, flat: false`), checks search responses and OperationOutcome warnings, and validates the patient reference on the returned records.

The request in `search(client, type, patientId, errors, warnings, category)` is:

```
const response = await client.request(
  type + "?patient=" + encodeURIComponent(patientId)
    + (category ? "&category=" + encodeURIComponent(category) : ""),
  { pageLimit: 0, flat: false }
);
```

Each clinical resource is linked to its patient by a FHIR reference: `MedicationRequest.subject`, `Condition.subject`, and `Observation.subject`, or `AllergyIntolerance.patient` and `Immunization.patient`. The application checks that references match the authorized patient and server. For two-source imports it keeps namespaced local identifiers and original source metadata so resources with identical logical IDs from different servers do not overwrite one another.

The [ingredient matching and cross-source screening code, lines 1063–1126](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L1063-L1126), supports medication reconciliation. MedicationRequest medication concepts and contained Medication resources supply medication codes and labels when available. The app compares available coding, normalized product names and certain explicitly identifiable ingredient combinations. It preserves the original prescription details and flags possible matches rather than automatically combining or discontinuing prescriptions.

Observation categorization uses LOINC codes and recorded FHIR categories. The app displays recorded results with their units, dates and sources and preserves complete Observation resources, including blood pressure panel components, in the selected export.

### Application architecture

```mermaid
flowchart TD
    A["SMART Health IT R4<br/>Authorized import"] --> D["My Medication Manager<br/>Review records and flag potential discrepancies"]
    B["Epic FHIR R4<br/>Authorized import"] --> D
    C["Patient-reported medications<br/>and supplements"] --> D
    D --> E["Confirmed medication reminders<br/>and dose history"]
    D --> F["Selected health summary<br/>SMART Health Link QR"]
    F --> G["Recipient reviews summary"]
```

*Figure 1. Application architecture. Earlier imports are temporary snapshots; sharing does not write to the recipient's EHR.*

## Requirement 3: SMART workflow and settings

The application uses the SMART on FHIR JavaScript client library, **fhirclient.js version 3.0.1**, loaded from jsDelivr. It is a public browser client and uses OAuth 2.0 authorization-code flow with PKCE (Proof Key for Code Exchange).

### Actual configuration

| Component                    | SMART Health IT                                                                                                                                         | Epic MyChart sandbox                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Launch type                  | Patient standalone; simulator launch type 3                                                                                                             | Patient standalone                                           |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir` (generated automatically; an approved custom simulator issuer can be supplied) | `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/` |
| Public client ID             | `my_web_app`                                                                                                                                            | `8338aa4f-148d-47fe-a437-be084f7880b0`                       |
| Redirect URI                 | `https://adhanson22.github.io/prescription-tracker/index.html`                                                                                          | Same                                                         |
| PKCE                         | `pkceMode: "required"`                                                                                                                                  | Same                                                         |
| Authorization entry point    | `launch.html`                                                                                                                                           | `launch.html?source=epic`                                    |

The default SMART simulator issuer uses a Base64url-encoded launch configuration defined in `launch.html`. The public FHIR base URL generated for the default patient standalone launch is:

```
https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir
```

### Requested scopes

| Scope                             | Purpose                                                          |
| --------------------------------- | ---------------------------------------------------------------- |
| `launch/patient`                  | Requests a patient context during standalone launch.             |
| `openid`                          | Requests OpenID Connect identity information.                    |
| `fhirUser`                        | Requests a FHIR reference identifying the authenticated user.    |
| `patient/Patient.read`            | Read the authorized patient's demographic resource.              |
| `patient/AllergyIntolerance.read` | Read allergy and intolerance records.                            |
| `patient/Condition.read`          | Read health conditions.                                          |
| `patient/MedicationRequest.read`  | Read prescription orders for medication management.              |
| `patient/Immunization.read`       | Read vaccination records.                                        |
| `patient/Observation.read`        | Read observations, including vital signs and laboratory results. |

The SMART Health IT branch requests all nine scopes above. The Epic branch explicitly requests `launch/patient openid fhirUser` in `launch.html`; access to Epic clinical APIs depends on the app's registered API permissions, patient authorization and the sandbox's supported endpoints. The application does not assume that all requested or configured permissions have been granted. When clinical searches are denied or unsupported, their limitations are shown rather than presenting them as negative clinical findings.

### How authorization works, from launch to retrieval

1. **Start from the app:** The welcome page leads to a sandbox choice. This is not independent application-account authentication. `launch.html` begins standalone authorization, without an EHR-provided launch token. Patient context is obtained at sign-in.
2. **Discover authorization endpoints:** The app supplies the FHIR server base URL (`iss`). The SMART client uses server discovery, including `{iss}/.well-known/smart-configuration`, to find its authorization and token endpoints.
3. **Start authorization:** `FHIR.oauth2.authorize()` receives the public client ID, scopes, redirect URI, issuer, and required PKCE option. The library prepares a state value and PKCE verifier/challenge and redirects the browser to the sandbox's authorization endpoint.
4. **Authenticate and authorize:** The user signs in at the sandbox and approves access. The authorization server redirects the browser to the registered `index.html` URL with an authorization code and state. The redirect URI must match the registered configuration so the code is returned to the intended application.
5. **Complete the exchange:** `FHIR.oauth2.ready()` in `initializeConnection()` handles the return, validates the saved authorization state, and exchanges the authorization code and PKCE verifier at the token endpoint. The returned access token and selected patient context allow the SDK to create an authorized FHIR client.
6. **Retrieve records:** `client.patient.read()` and `client.request()` use the client to make authorized FHIR requests. The SDK sends the access token as a Bearer credential. The displayed data is returned for the patient in the authorized context.

The client ID identifies the application and may be public. It is **not** a client secret or access token. A client secret authenticates a confidential client; it is not appropriate to embed one in static browser code. The access token is a temporary credential issued at runtime and must remain private.

Relevant code locations for the recording:

| Component | Source code |
| --- | --- |
| Welcome and connection options | [index.html, lines 433–455](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L433-L455) |
| SMART library | [launch.html, line 7](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/launch.html#L7) |
| Patient standalone configuration and issuer | [launch.html, lines 21–39](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/launch.html#L21-L39) |
| Authorization function, client ID, scopes, redirect URI, issuer and PKCE | [launch.html, lines 43–53](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/launch.html#L43-L53) |
| Authorization return and token exchange | [index.html, lines 772–784](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L772-L784), especially line 779: `FHIR.oauth2.ready()` |
| Patient context and clinical resource retrieval | [index.html, lines 833–845](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L833-L845), particularly lines 834 and 839–840 |
| Authorized patient-specific FHIR request | [index.html, lines 914–928](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L914-L928), especially line 918 |

The SDK performs discovery, PKCE generation, the authorization-code exchange, and attachment of the access token. These are not separate hand-written network requests in the application. During the demonstration, explain the protocol steps using the actual SDK calls without displaying real runtime credentials.

### SMART authorization sequence

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as Medication Manager
    participant S as SMART authorization server
    participant F as FHIR server
    P->>A: Select sandbox
    A->>F: Discover SMART configuration
    F-->>A: Authorization and token endpoints
    A->>S: Authorize with PKCE challenge
    P->>S: Sign in and approve access
    S-->>A: Browser redirect with code and state
    A->>S: Exchange code and PKCE verifier
    S-->>A: Access token and patient context
    A->>F: Patient-specific GET with Bearer token
    F-->>A: Authorized FHIR resources
    A-->>P: Display patient information
```

*Figure 2. SMART standalone authorization and authorized patient FHIR retrieval. The SMART SDK handles protocol steps.*

## Requirement 4: Accurate and understandable information

The application distinguishes between the EHR's original prescription status, what the patient reports taking, and whether a reminder has been enabled. An active prescription in the EHR does not necessarily establish that the patient is taking it. Original medication product descriptions, instructions and source information remain visible.

Reconciliation concerns have explanatory labels and red indicators; possible overlaps or ingredient matches are marked for review rather than treated as confirmed duplicate treatment. Prescription information and patient-reported use remain separate. If instructions are missing or inconsistent, reminders are paused until supported current instructions are separately confirmed. A local discrepancy report cannot change the EHR or confirm a clinical decision.

For clinical information, dates, units, recorded results, and source labels are retained. The app distinguishes a category that returned no records from an unsuccessful or unsupported search or an incomplete response. Missing information is presented as **Not recorded** or **Not available**, as appropriate. An empty allergy section does not imply no known allergies, and missing lab results do not imply normal results. Search warnings and retrieval limitations are also included in shared summaries when relevant.

Measurement history defaults to the last five available observations per distinct measurement or test type, with options for ten or all available. This affects the preview and the next QR only. It does **not** limit selected allergies, conditions, prescriptions, patient-reported medications or vaccinations. Vital signs and body measurements are distinguished from laboratory results and other observations. The receiving viewer controls its own layout; the document contains grouped narratives and structured records.

Refreshing the preview applies choices to currently loaded records; it does not refresh the EHR. Reconnect to import newer records. The app is displaying selected returned information, not a complete longitudinal EHR.

## Requirement 5: Responsible development

### Synthetic data and secret protection

This prototype is designed only for synthetic records in the SMART Health IT and Epic sandboxes. No real patient information should be entered, imported or shared. The application uses static HTML, CSS and JavaScript hosted on GitHub Pages. It has no private application database or server-side authentication of its own.

The public client IDs and public redirect configuration are intentionally visible. No client secret, password, authorization code or access token is hard-coded in the current application. SMART authorization credentials are obtained at runtime and handled by the SDK in browser session storage. Sign out clears local session storage and stops reminders. Signing out is not a guarantee that the remote sandbox session has been revoked.

When linking sources, only synthetic record snapshots and source metadata—not OAuth tokens—are transferred between sandbox authorizations. Optional same-browser saving uses localStorage for fictional medication schedules, notes, reported medications, dose history and preferences. It does not save login tokens. Reconnecting the same patient/source set restores eligible unchanged entries; changed or unmatched prescription records require review. Reminders must be re-enabled after a new visit. Reset demo clears the saved local setup without changing the original EHR record.

Browser storage is not protected production clinical storage. It is not appropriate for real patient data or a shared device. In the recording and submitted materials, authorization codes, access tokens, passwords, secrets and other temporary credentials must not be shown.

### Current limitations

- FHIR retrieval is read-only; the app does not create, modify or reconcile EHR prescriptions.
- Discrepancy reporting and provider-contact drafts are local demonstrations and are **not sent** to a physician or pharmacy.
- Source linking is supported for two synthetic sandboxes, using matching name/date of birth plus patient confirmation; it is not production patient identity resolution. Earlier imports expire after up to one hour, and the app maintains only the current authorized connection.
- Potential duplicate/ingredient matching is a limited screening heuristic, not a validated medication equivalence, interaction, dosing or clinical decision support system.
- Incomplete, unsupported or contradictory prescription instructions cannot safely drive automatic reminders; user-confirmed local instructions do not alter the source order.
- Reminders depend on the signed-in page remaining active, browser/device settings and permission. There is no reliable closed-app or background push service. Local dose history is patient-reported, not proof of administration or adherence.
- The sandbox may return incomplete or unavailable information, and Epic currently requests vital signs and laboratory observations rather than all observation categories.
- The selected summary is based on the IPS structure, not a claim of formally validated International Patient Summary profile conformance. It is not a complete clinical record.

Future production improvements would require secure application authentication, protected storage, stronger identity matching, appropriate privacy and security controls, clinical safety validation, authorized provider communication, secure link access, reliable background notifications, and interoperability testing. None of these planned production features should be mistaken for currently deployed functionality.

## Requirement 6: Kill the Clipboard — SMART Health Link

### What problem the feature addresses

Patients may be asked to fill out the same medication lists, allergies, conditions and other clinical information when visiting different healthcare organizations. Manual transcription and reliance on memory may omit details or obscure discrepancies between EHR records and actual medication use.

The **Kill the Clipboard** feature replaces repeated transcription of available information with a patient-directed digital sharing workflow. A recipient can review source-labelled prescriptions, patient-reported medications and potential reconciliation concerns together rather than relying on a list from one healthcare organization. This gives the clinician a starting point for verification.

### How the feature works

1. In **My Health Information – SMART Health Link**, the patient selects imported prescriptions, patient-reported medications and supplements, allergies, conditions, vaccinations and/or measurements. Selected information may include records from both linked synthetic sources.
2. The patient reviews the preview, chooses the measurement history limit and decides whether to include medication reconciliation concerns and medication review suggestions. The last five or ten setting applies separately to each measurement/test type; other selected categories are not limited.
3. The patient explicitly confirms sharing. Patient identity and selected categories are included, not the entire patient record. Individual local dose history and private discrepancy notes are excluded; summarized reconciliation concerns may be included.
4. [`ipsBundle(data)` (index.html, line 4019 onward)](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L4019-L4038) assembles an IPS-inspired FHIR R4 document Bundle with a Composition referencing the Patient and selected FHIR resources. Imported orders remain MedicationRequest resources; self-reported entries are represented by MedicationStatement resources, including reported start or stop dates when available. Preliminary DetectedIssue resources and narratives represent selected reconciliation concerns. When imported prescriptions and reconciliation concerns are included, active prescriptions written at least one year ago whose current use is not reviewed or is unsure are also identified in the recipient's QR summary as **Medication review suggested**. Age-only suggestions use an amber narrative, not DetectedIssue resources or a determination of expiry; if an existing concern already applies, the age-review explanation is included with it rather than duplicating the entry. Original EHR status and reminder eligibility remain unchanged. Provenance and retrieval notes preserve source traceability and limitations.
5. [`createHealthLink()` (index.html, lines 3957–4003)](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L3957-L4003) generates a random 256-bit encryption key and uses **jose 4.15.5** to encrypt the document as JWE (`alg: dir`, `enc: A256GCM`). The encrypted file is hosted through the public [SMART Health Link demo API](https://api.vaxx.link). The runtime management token is used for upload and is not included in the shared document or link.
6. The app constructs a SMART Health Link containing the retrieval URL and decryption key, supplies a link for the [SMART Health Link viewer](https://viewer.tcpdev.org/), and renders a QR code using **qrcodejs 1.0.0** ([`drawQr()`, lines 4006–4016](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html#L4006-L4016)).
7. The recipient scans the QR code or opens the link to review the selected records, source details and reconciliation concerns. The receiving viewer provides structured and narrative displays. Generate a new QR after changes to the selections or summary.

### Medication reconciliation and sharing workflow

```mermaid
flowchart TD
    A["Import prescriptions and<br/>patient-reported medications"] --> B["Compare records and flag<br/>potential discrepancies"]
    B --> C["Select records and<br/>reconciliation concerns"]
    C --> D["Assemble selected FHIR R4<br/>document Bundle"]
    D --> E["Encrypt summary and create<br/>SMART Health Link QR"]
    E --> F["Clinician reviews, verifies and<br/>reconciles as appropriate"]
```

*Figure 3. Kill the Clipboard workflow. Patient-reported information and selected source records support, but do not replace, clinical medication reconciliation.*

### How this supports medication reconciliation

For example, a fictional patient receiving care from two healthcare organizations may have an older prescription still listed as active in one EHR and a potentially overlapping prescription in another. The patient can compare both source records, report which prescription they take or are unsure about, record a potential discrepancy, and include the concern in the shared summary. If the products contain matching active ingredients but differ in strength or formulation, the app identifies a possible overlap rather than assuming they are interchangeable.

The clinician can review the source records, reported use, outside prescriptions and supplements together, ask follow-up questions, and verify the medication list. The QR does not change either original prescription.

### Benefits and current limitations

This workflow is intended to reduce repeated data collection and transcription, improve visibility of potential medication discrepancies, and give healthcare professionals a more useful starting point for reconciliation. It does not eliminate the need for patient confirmation, clinician review, or collecting missing information. The application does not automatically import the summary into a recipient's EHR, send a message to the clinician, or complete clinical reconciliation. These benefits are the intended value of the prototype, not measured clinical outcomes.

The QR link carries the ability to decrypt the selected information, and anyone with the link may be able to read it. The demo service is used only with fictional information. A real-world implementation would require secure hosting, appropriate recipient-access restrictions, link expiration/revocation, and validated privacy and security controls. This is an IPS-inspired selected summary, not a claim of formally validated IPS conformance.

## Project files and references

| File          | Purpose                                                                                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `index.html`  | Patient-facing interface, SMART return processing, FHIR data retrieval, medication review and scheduling, local saving, selected health information and QR creation. |
| `launch.html` | SMART and Epic standalone authorization configuration.                                                                                                               |
| `health.html` | Static hosting smoke check.                                                                                                                                          |
| `.nojekyll`   | Serves static files directly through GitHub Pages.                                                                                                                   |
| `README.md`   | Launch instructions and project explanations.                                                                                                                        |

Technical references:

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [SMART JavaScript client library](https://docs.smarthealthit.org/client-js/)
- [FHIR R4 specification](https://hl7.org/fhir/R4/)
- [International Patient Summary implementation guide](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [SMART Health IT Launcher](https://launch.smarthealthit.org/)
- [Epic on FHIR](https://fhir.epic.com/)

The starter repository, open-source libraries and AI-assisted development were used during this project. The application remains a sandbox prototype, and its operation, limitations and relevant code are explained in the accompanying demonstration.
