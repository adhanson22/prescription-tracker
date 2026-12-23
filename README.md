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
| First URL to open | [My Medication Manager — V2](https://adhanson22.github.io/prescription-tracker/) |
| Supported sandboxes | SMART Health IT R4 and Epic MyChart FHIR R4 |
| Launch mode | Patient standalone launch (SMART simulator launch type 3) |
| Public settings to enter | None for the preconfigured SMART Health IT and Epic connections. A custom SMART patient requires the simulator's FHIR Base URL. Epic requires access to an authorized synthetic test account. Configuration is described in Requirement 3. 

The application supports SMART Health IT R4 and Epic MyChart FHIR R4, offering both standard and custom patient connections through the SMART Health IT sandbox.

### Steps to launch and explore the application

1. Open [My Medication Manager — V2](https://adhanson22.github.io/prescription-tracker/) in a web browser.

2. On the welcome screen, select **Sign in**, then choose one of the following connection options:

   - **Connect SMART Health IT sandbox (recommended):** On **Patient Login**, select an available synthetic patient and select **Login** using the simulator's demo authentication process. No personal login credentials are required. On **Authorize App Launch**, review the requested permissions and select **Approve** to authorize the application to access the selected patient's FHIR records.

   - **Connect Epic MyChart sandbox:** Sign in using an authorized synthetic Epic test account. The MyChart authorization screen lists the application as **Personal Health & Medication Manager**, offered by A.F. Winter Group LLC, the developer's own company. Review the third-party privacy disclosure and requested permissions, then approve access to authorize the application to retrieve the selected patient's FHIR records.

   - **Connect custom SMART sandbox patient:** Expand the custom connection option and select **Open SMART Health IT Launcher**, or visit the [SMART Health IT Launcher](https://launch.smarthealthit.org/). Choose FHIR R4 and Patient Standalone Launch, select a synthetic patient, and copy the generated Server's FHIR Base URL. Return to My Medication Manager, paste the URL into the custom connection field and select **Connect**. Complete the simulator's demo authentication process, review the requested permissions and approve access to the selected patient's FHIR records.

3. **Success:** Following authorization, the application opens **Today's Schedule**, displaying the patient's name, connected health record source, import status and returned prescription count.

4. **Connect an additional health record (optional):** Select **Connect another health record** or open **My Connected Health Records** from the navigation menu. Choose an additional supported sandbox connection and complete authorization. Confirm that both records represent the same fictional patient. The application checks the patient's name and date of birth and requires explicit confirmation before linking records. Connect all intended health record sources before reviewing medications and configuring reminders.

5. Select **Continue** or open **My Medications**. Review automatically identified medication reconciliation concerns, including potential duplicate prescriptions, ingredient overlaps, ended treatment periods and older prescriptions that may require review. Expand active and past prescriptions to view their original details, originating EHR and recorded status. Indicate whether you are taking each medication, not taking it, or unsure.

6. Select **Report a discrepancy** to document prescription concerns, when applicable, and select **Save local discrepancy**. Use **Contact my healthcare provider (demo)** to prepare a communication draft if clarification is needed. Messages are not sent. Contact your healthcare provider independently using a verified recipient and approved communication channel.

7. Select **+ Add Medication** to enter additional prescriptions, over-the-counter medications, vitamins or supplements that may not appear in your connected health records.

8. Configure calendar reminders for eligible medications and supplements according to confirmed instructions. Open **Today's Schedule** to explore daily and weekly calendar views. Record taken or missed doses and review recorded activity in **Medication History**.

9. Open **Alert Center** to enable medication reminders, configure notification preferences and select **Test notification**. Select **Save demo schedule** if you want to retain eligible medication information, discrepancy reports and history in the same browser.

10. Open **My Health Information – SMART Health Link**. Select the health information you would like to share and choose the desired measurement history: last five, last ten or all available measurements. Select **Refresh preview** to review the selected information. Measurement limits apply per measurement or laboratory test type and do not limit other selected clinical categories.

11. Select **Go to SMART Health Link QR**, then **Create health summary QR (demo)**. Confirm the selected information and scan the generated QR code or copy and paste the generated viewer link into a web browser to review the health summary.

12. Select **Sign out** when finished.

Patient records, returned prescription counts and available clinical information may vary depending on the selected synthetic patient and sandbox. A calendar with no reminders initially is expected until eligible medication instructions are reviewed and confirmed.

### Troubleshooting and reset

- If sign-in or import fails, review the displayed message and reconnect the applicable sandbox.
- If imported information is incomplete or unavailable, review the connection details in **My Connected Health Records**.
- Select **Reset demo** to clear saved local demonstration information without modifying the original EHR records.
- The [health check](https://adhanson22.github.io/prescription-tracker/health.html) confirms static website availability.

All demonstrations must use synthetic patient data only.

## Requirement 1: Working app and clear purpose

### Who it is for

My Medication Manager is a patient-facing application designed for individuals managing one or more medications, particularly those receiving care from multiple healthcare providers and healthcare organizations or managing complex medication regimens. It supports patients in organizing their medication information, reviewing current medication use, identifying potential discrepancies, managing personalized medication reminders and sharing selected health information with healthcare professionals.

### What problem it addresses

Medication reconciliation is a significant challenge when patients receive care across multiple healthcare organizations. Prescription information may be fragmented across different electronic health record (EHR) systems, creating an incomplete or inconsistent representation of a patient's current medication regimen. Prescriptions listed as active may no longer reflect actual medication use, medications prescribed by different providers may contain overlapping active ingredients, and outside prescriptions, over-the-counter medications, vitamins and supplements may not be documented. These discrepancies and omissions can create potential patient safety risks, including unintended duplicate therapy, medication interactions and treatment decisions based on incomplete information.

Patients managing multiple medications may also face complex regimens with different administration times, dosing frequencies, treatment durations and instructions. Managing these varying requirements, remembering when medications were taken and tracking missed doses can create an additional burden for patients and increase the potential for medication administration errors.

Patients are also frequently asked to reconstruct their medication lists, allergies, medical conditions and other health information when seeking care from different healthcare professionals. Repeated information collection and manual transcription can contribute to omissions and inconsistencies.

My Medication Manager leverages SMART on FHIR interoperability to bring available health records and patient-reported information together in a single patient-facing application. It identifies potential medication discrepancies for clinical review, supports ongoing medication management through personalized reminders, calendars, notifications and medication history, and enables patient-directed information sharing through its Kill the Clipboard functionality. The application is designed to support patient safety, engagement and medication reconciliation while preserving the original EHR records and the healthcare professional's responsibility for clinical decisions.

### What the user can do with it

- **Connect health records:** Retrieve available prescriptions and clinical information from SMART Health IT or Epic and consolidate separately authorized health records for the same fictional patient.

- **Support medication reconciliation:** Compare original EHR prescription records with patient-reported medication use (Taking, Not taking or Unsure). Identify potential duplicate prescriptions, ingredient overlaps, outdated prescription information and other discrepancies. Document concerns for healthcare professional review and prepare provider communication drafts when needed. Patients must contact their healthcare providers independently.

- **Add patient-reported medications and supplements:** Record prescriptions obtained outside connected healthcare organizations, over-the-counter medications, vitamins and supplements. Document reported start and discontinuation dates when available.

- **Manage medication schedules and reminders:** Configure personalized reminders based on confirmed medication instructions, including supported daily, weekly, hourly interval and as-needed workflows. View daily and weekly calendars, update eligible reminder settings and manage multiple medication schedules in one place.

- **Track medication activity:** Record actual administration times and missed doses, review medication history and adjust future reminders when supported by confirmed instructions.

- **Receive medication notifications:** Configure supported browser notifications, sounds and vibration while the signed-in application page remains active. Browser notifications do not disclose the patient's identity or medication name. Selecting a notification opens the medication calendar without automatically recording medication administration.

- **Save and restore medication information:** Optionally retain eligible medication schedules, patient-reported entries, discrepancy information, preferences and dose history in the same browser for subsequent synthetic demonstration sessions.

- **Access medication education:** Use integrated MedlinePlus links to access medication information when available.

- **Kill the Clipboard:** Select and review imported prescriptions, patient-reported medications and supplements, medication reconciliation concerns, allergies, conditions, vaccinations, vital signs and laboratory results. Customize the measurement history and generate a SMART Health Link QR code that allows healthcare professionals to review selected information without requiring the patient to manually transcribe it.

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
