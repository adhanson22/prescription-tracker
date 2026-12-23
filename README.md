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

Patients managing multiple medications may also face complex regimens with different administration times, dosing frequencies, treatment duration and instructions. Managing these varying requirements, remembering when medications were taken and tracking missed doses can create an additional burden for patients and increase the potential for medication administration errors.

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

The starter application supported patient standalone SMART authorization, a patient summary and SMART Health Link creation. My Medication Manager — V2 extends that foundation into an interactive, patient-facing medication management, reconciliation and health information sharing application.

| Starter application | My Medication Manager — V2 improvements |
| --- | --- |
| Single SMART Health IT sandbox | SMART Health IT and Epic MyChart sandbox authorization, custom SMART patient connections, and source-labelled consolidation of separately authorized synthetic health records. |
| Basic prescription summary | Expandable active, past and patient-reported medication records, preserving original prescription details and originating EHR information. |
| EHR-recorded prescription data | Distinguishes original EHR prescription status from patient-reported current medication use (Taking, Not taking or Unsure). |
| No dedicated medication reconciliation workflow | Identifies potential duplicate prescriptions, shared active ingredients, ended treatment periods, older active prescriptions requiring review and patient-reported discrepancies. Supports local discrepancy documentation and provider communication drafts. |
| No medication scheduling or dose tracking | Personalized medication reminders, daily and weekly calendars, supported scheduling adjustments, actual administration times and missed-dose history. |
| No dedicated medication notification workflow | Configurable browser notifications, sounds and supported vibration, with notification links opening the medication calendar while the signed-in application page remains active. |
| No patient-reported medication workflow | Patient-entered prescriptions, over-the-counter medications, vitamins and supplements, including reported start and discontinuation dates. |
| No persistent medication management setup | Optional same-browser saving and restoration of eligible synthetic medication schedules, patient-reported entries, discrepancy information, preferences and dose history. |
| No dedicated medication education workflow | Integrated MedlinePlus medication education links. |
| Basic patient summary | Patient-directed selection of health information, with the last five, ten or all available observations per measurement or laboratory test type. |
| SMART Health Link/QR | **Kill the Clipboard enhancement:** selective sharing of health information from linked sources, imported prescriptions, patient-reported medications and supplements, reconciliation concerns and medication review suggestions, together with source information and relevant clinical history. |

The key contribution of My Medication Manager — V2 is the integration of **medication reconciliation support, ongoing medication management and patient-directed health information sharing** within a single application designed to support patient safety and engagement.

## Requirement 2: FHIR data retrieval and use

**Supported sandboxes:**

- SMART Health IT R4: `https://launch.smarthealthit.org/v/r4/sim/…/fhir`
- Epic FHIR R4: `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/`

The application retrieves synthetic patient data within the authorized SMART patient context. All FHIR retrieval requests are read-only. Patient-reported medication information, discrepancy reports and reminder settings do not modify the original EHR records.

### Resources and requests

| FHIR R4 resource | Requests (all GET) | Used for |
| --- | --- | --- |
| Patient | `Patient/{id}` via `client.patient.read()` | Patient identity and demographics; validation of the authorized patient context. |
| MedicationRequest | `MedicationRequest?patient={id}` | Imported prescriptions, medication names and codes, recorded status, dosage instructions, treatment dates, reconciliation review and reminder eligibility. |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Allergy and intolerance information. |
| Condition | `Condition?patient={id}`; Epic adds `&category=problem-list-item` | Health conditions and problem-list information. |
| Immunization | `Immunization?patient={id}` | Vaccination history. |
| Observation | `Observation?patient={id}`; Epic uses separate searches with `&category=vital-signs` and `&category=laboratory` | Body measurements, vital signs, laboratory results and other returned observations. |

`{id}` represents the patient identifier obtained at runtime from the authorized SMART patient context. No actual patient identifiers or authorization credentials are included in these examples.

### How the resources relate

Clinical resources reference the associated Patient through `subject` (MedicationRequest, Condition and Observation) or `patient` (AllergyIntolerance and Immunization). The application validates these references against the authorized patient and source server. When records are imported from multiple sources, source-specific identifiers and originating EHR information are retained to prevent records with identical logical IDs from overwriting one another.

MedicationRequest resources provide medication names, codes, recorded dosage instructions and status information for medication review, reconciliation support and eligible reminder configuration.

Observation resources are categorized using LOINC codes and recorded FHIR categories, retaining available measurement dates, units, results and source information. Complete Observation resources, including blood pressure panel components, are preserved in the selected export.

Patient-reported medications are maintained locally and separately from imported prescriptions. When selected for sharing, they are represented as locally generated FHIR MedicationStatement resources in the exported health summary. These resources are not written back to the originating EHR.

### Code implementation

FHIR retrieval and processing are implemented in [`index.html`](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html).

- `initializeConnection()` obtains the authorized SMART client and initiates the retrieval of patient records.
- `loadSummary()` obtains the authorized patient ID and FHIR server URL, retrieves the Patient resource and requests the associated clinical resources.
- `search()` dynamically constructs authorized FHIR GET requests using the resource type, authorized patient identifier and applicable search category. It processes paginated responses, checks search warnings and validates patient references.
- Medication matching and cross-source screening compare available medication codes, normalized product names and identifiable ingredient combinations to flag potential discrepancies without modifying the original prescriptions.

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

My Medication Manager uses the SMART on FHIR JavaScript client library, `fhirclient` version 3.0.1, loaded from jsDelivr. The application operates as a public browser-based client and uses the OAuth 2.0 authorization-code flow with PKCE (Proof Key for Code Exchange).

### SMART configuration

| Component | SMART Health IT sandbox | Epic MyChart sandbox |
| --- | --- | --- |
| Launch type | Patient standalone launch (simulator launch type 3) | Patient standalone launch |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir` | `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/` |
| Public client ID | `my_web_app` | `8338aa4f-148d-47fe-a437-be084f7880b0` |
| Redirect URI | `https://adhanson22.github.io/prescription-tracker/index.html` | Same |
| PKCE | `pkceMode: "required"` | Same |
| Authorization entry point | `launch.html` | `launch.html?source=epic` |

The default SMART Health IT FHIR server base URL (`iss`) is generated automatically in `launch.html` using an encoded simulator configuration for patient standalone launch. The SMART client library uses this URL to discover the server's authorization and token endpoints.

The application also supports custom R4 simulator FHIR base URLs generated through the [SMART Health IT Launcher](https://launch.smarthealthit.org/). These FHIR base URLs are used programmatically and are not intended to serve as application launch pages.

### Requested scopes

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Requests patient context during standalone launch. |
| `openid` | Requests OpenID Connect authentication and identity information. |
| `fhirUser` | Requests a FHIR reference identifying the authenticated user. |
| `patient/Patient.read` | Permits reading the authorized patient's demographic information. |
| `patient/AllergyIntolerance.read` | Permits reading allergy and intolerance records. |
| `patient/Condition.read` | Permits reading health conditions and problems. |
| `patient/MedicationRequest.read` | Permits reading prescription records for medication management and reconciliation support. |
| `patient/Immunization.read` | Permits reading vaccination records. |
| `patient/Observation.read` | Permits reading observations, including body measurements, vital signs and laboratory results. |

The SMART Health IT authorization configuration requests all nine scopes listed above.

The Epic authorization configuration explicitly requests `launch/patient openid fhirUser`. Access to Epic clinical resources depends on the application's registered API permissions, patient authorization and supported sandbox endpoints.

Requested permissions do not necessarily equal granted permissions. The application identifies retrieval failures, restricted access and unavailable information rather than interpreting missing records as negative clinical findings.

### SMART authorization workflow

1. **Standalone launch:** The patient opens My Medication Manager and selects a health record source. The application initiates standalone authorization through `launch.html`, without an EHR-provided launch token. Patient context is established through the authorization process.

2. **Server discovery:** The application supplies the selected FHIR server base URL (`iss`). The SMART client library discovers the server's authorization and token endpoints using SMART configuration discovery, including `{iss}/.well-known/smart-configuration`.

3. **Start authorization:** `FHIR.oauth2.authorize()` receives the public client ID, requested scopes, redirect URI, FHIR server base URL and required PKCE setting. The library prepares the authorization request, including a state value and PKCE challenge, and redirects the browser to the authorization server.

4. **Patient authentication and authorization:** The patient authenticates through the selected sandbox and reviews the requested access permissions. Upon successful authorization, the authorization server redirects the browser to `index.html` with an authorization code and state. The redirect URI must match the applicable registered application configuration.

5. **Complete authorization and token exchange:** `FHIR.oauth2.ready()`, called within `initializeConnection()`, handles the authorization return and completes the authorization-code exchange using the PKCE verifier. The access token and authorized patient context allow the library to establish an authorized FHIR client.

6. **Retrieve FHIR resources:** The application uses `client.patient.read()` and `client.request()` to retrieve patient-specific FHIR resources. The library attaches the access token as a Bearer credential to authorized requests. The application uses the returned resources to populate medication management, reconciliation support and selected health information views.

Each additional health record source requires a separate authorization process. Authorization to one healthcare organization's records does not automatically provide access to another organization's records.

### Client ID, client secret and access token

The public client ID identifies the application to the authorization server. It is not a password, client secret or access token.

As a public browser-based application, My Medication Manager does not embed a confidential client secret in its source code. PKCE helps protect the authorization-code exchange.

The access token is a runtime credential that permits access to authorized FHIR resources. Access tokens, authorization codes, passwords and PKCE verifiers are not published in the repository or application documentation.

### Relevant source code

| Component | Source code |
| --- | --- |
| Welcome screen and health record connection options | [`index.html`](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html) |
| SMART client library, standalone launch configuration, issuer, client IDs, scopes, redirect URI and PKCE | [`launch.html`](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/launch.html) |
| Starting authorization | `FHIR.oauth2.authorize()` in `launch.html` |
| Completing authorization and obtaining the authorized SMART client | `FHIR.oauth2.ready()` within `initializeConnection()` in `index.html` |
| Authorized patient context and resource retrieval | `loadSummary()` in `index.html` |
| Patient-specific FHIR requests and response processing | `search()` and `client.request()` in `index.html` |

The SMART client library handles authorization endpoint discovery, PKCE generation, the authorization-code exchange and access-token attachment. The application uses the resulting authorized client rather than implementing these protocol steps as separate network requests.

### SMART authorization sequence

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as My Medication Manager
    participant S as SMART Authorization Server
    participant F as FHIR Server

    P->>A: Select health record source
    A->>F: Discover SMART configuration
    F-->>A: Authorization and token endpoints
    A->>S: Authorization request with PKCE challenge
    P->>S: Authenticate and authorize access
    S-->>A: Browser redirect with authorization code and state
    A->>S: Exchange authorization code and PKCE verifier
    S-->>A: Access token and patient context
    A->>F: Authorized patient-specific FHIR GET requests
    F-->>A: Return authorized FHIR resources
    A-->>P: Display patient health information
```

*Figure 2. SMART standalone authorization, authorization-code exchange and authorized patient-specific FHIR resource retrieval.*

### Technical references

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [SMART on FHIR JavaScript Client Library](https://docs.smarthealthit.org/client-js/)

## Requirement 4: Accurate and understandable information

### Presentation of health information

My Medication Manager presents health information through a patient-facing interface with clearly labelled navigation, expandable medication records, calendar views, visual status indicators and organized health information categories.

The application distinguishes between:

- Original EHR prescription status.
- Patient-reported medication use (Taking, Not taking or Unsure).
- Medication reminder and dose-recording status.
- Imported prescriptions and patient-reported medications or supplements.
- Healthcare record sources and previously imported snapshots.

An active prescription in an EHR does not necessarily establish that the patient is currently taking it. Original medication names, strengths, dosage instructions, recorded treatment dates and originating healthcare record sources remain visible when available.

Potential medication discrepancies, including possible duplicate prescriptions, overlapping active ingredients, ended documented treatment periods and differences between EHR-recorded status and patient-reported use, are highlighted through visual indicators and explanatory messages.

These indicators identify potential medication reconciliation concerns rather than confirmed medication errors. Patients can document discrepancies for discussion with healthcare professionals without modifying the original EHR records.

Medication reminders and daily or weekly calendar views distinguish scheduled reminders, recorded doses, skipped doses and missed or overdue doses. Actual administration times and medication history remain separate from the original prescription record.

### Handling missing and unavailable information

The application distinguishes between information that was not recorded, searches that returned no records, unsuccessful or unsupported requests, and responses that may be incomplete.

Missing information is presented as **Not recorded** or **Not available**, as appropriate, rather than interpreted as a negative clinical finding.

For example:

| Missing or uncertain information | Application interpretation |
| --- | --- |
| No allergy records returned | Does not establish that the patient has no known allergies. |
| No condition records returned | Does not establish that the patient has no medical conditions. |
| No laboratory results returned | Does not indicate normal laboratory results. |
| No matching prescription returned | Does not establish that the patient is not taking the medication. |
| Missing or inconsistent medication instructions | Requires confirmation of current instructions before applicable reminders can be configured. |
| EHR prescription listed as active | Does not independently confirm current medication use. |
| Possible medication overlap | Indicates a potential reconciliation concern, not a confirmed duplicate treatment. |

Import status indicators, explanatory messages and retrieval warnings communicate when health information may be incomplete or unavailable. Relevant limitations are also retained in the shared health summary.

### Data limitations and selective presentation

Clinical information is presented with available recorded values, dates, units and originating healthcare record sources. Vital signs, body measurements, laboratory results and other observations are organized by category and measurement type to support readability.

Patients can select the five most recent measurements, ten most recent measurements or all available measurements per individual measurement or test type. The default is five.

This measurement limit applies only to body measurements, vital signs, laboratory results and other observations. It does not restrict selected prescriptions, patient-reported medications and supplements, allergies, health conditions or vaccination records.

The application communicates the following data limitations:

- Returned information depends on the connected healthcare record sources, granted permissions and supported FHIR endpoints.
- Previously imported health records are dated snapshots rather than simultaneous live EHR connections.
- Refreshing the health information preview applies selections to currently loaded records; it does not retrieve updated EHR information.
- Patient-reported information is not independently clinically verified.
- Potential medication reconciliation concerns require appropriate professional review.
- The selected health summary represents available and selected information, not a complete longitudinal health record.
- External SMART Health Link viewers may control how shared information is organized and displayed.

My Medication Manager is designed to support informed patient participation, medication reconciliation and communication with healthcare professionals while preserving the distinction between recorded clinical information, patient-reported information and application-generated indicators.

## Requirement 5: Responsible development

### Synthetic data and secret protection

My Medication Manager is a functional prototype designed exclusively for synthetic patient data in the SMART Health IT and Epic MyChart sandboxes. The current implementation is not intended for use with real patient information.

The application uses HTML, CSS and JavaScript hosted on GitHub Pages and implements SMART on FHIR authorization using the OAuth 2.0 authorization-code flow with PKCE.

Public client IDs, FHIR server URLs and redirect URI configurations are intentionally visible. No client secret, password, authorization code or access token is hard-coded in the application.

Authorization credentials are obtained at runtime and managed by the SMART client library using browser session storage. Signing out clears the application's session storage and stops active reminders but does not necessarily revoke the remote authorization session.

Sensitive credentials are excluded from application documentation and should not be displayed in demonstration recordings or submitted materials.

### Data storage and sharing

When healthcare record sources are linked, synthetic record snapshots and source metadata are retained temporarily in browser session storage without transferring OAuth tokens between sources.

Optional same-browser saving retains fictional medication schedules, patient-reported medications, discrepancy notes, dose history and preferences using localStorage. Authentication credentials are not included in the saved medication setup. The **Reset demo** function clears applicable saved demonstration information without modifying original EHR records.

Selected health summaries are encrypted in the browser before being uploaded to a public SMART Health Link demonstration service. Patients select and confirm the information they wish to share. Anyone possessing the functional link or QR code may be able to access the shared summary.

The current browser storage and demonstration sharing services are intended exclusively for synthetic data.

### Current limitations

- **EHR integration:** FHIR access is read-only. The application does not create, modify or discontinue prescriptions in connected EHR systems.
- **Medication reconciliation:** Potential discrepancies and ingredient overlaps are identified for professional review. The application is not a clinically validated medication reconciliation, drug interaction, dosing or clinical decision support system.
- **Provider communication:** Discrepancy reports and provider-contact drafts are maintained locally and are not transmitted directly to healthcare professionals.
- **Patient identity and source linking:** Connecting two synthetic healthcare record sources relies on matching patient demographics and patient confirmation. Earlier imports are temporary snapshots rather than simultaneous live EHR connections.
- **Medication reminders:** Notifications depend on an active signed-in application page, supported browser settings and permissions. Reliable closed-app and background notifications are not currently supported.
- **Medication history:** Recorded administration times and dose history are patient-reported and are not independently verified.
- **Data availability:** Retrieved information depends on granted permissions, sandbox capabilities and supported FHIR endpoints.
- **Health information sharing:** The selected health summary uses an IPS-based structure but has not been formally validated for full IPS profile conformance. The current demonstration does not provide independent recipient authentication or application-managed link revocation.

### Future production considerations

Before deployment for real patient use, additional development and validation would be required, including secure application authentication, protected data storage, robust patient identity matching, privacy and consent controls, clinical safety validation, authorized provider communication, enhanced health information sharing controls, reliable background notifications and expanded interoperability testing.

These represent future production requirements rather than currently implemented functionality.

## Requirement 6: Kill the Clipboard — SMART Health Link

### Purpose

Patients receiving care across multiple healthcare organizations are frequently asked to reconstruct their medication lists, allergies, medical conditions and other health information. Repeated information collection and manual transcription can contribute to omissions, inconsistencies and incomplete representations of a patient's health history.

The **Kill the Clipboard** feature in My Medication Manager addresses this challenge by enabling patients to consolidate available health information from connected healthcare records and patient-reported entries, review the information, and selectively share a digital health summary through a SMART Health Link QR code.

Beyond reducing administrative burden and repeated information collection, the feature supports medication reconciliation and patient safety by bringing potential medication discrepancies to the attention of healthcare professionals. It enables the recipient to review original prescriptions, patient-reported medication use, medications obtained outside connected healthcare organizations and potential reconciliation concerns together.

This provides a more informed starting point for clinical verification and medication reconciliation while supporting patient participation in managing and sharing their health information.

### Information available for sharing

Patients can select the following health information:

- Imported prescriptions from connected healthcare records.
- Patient-reported prescription medications, over-the-counter medications, vitamins and supplements.
- Patient-reported medication use and reported initiation or discontinuation dates, when available.
- Potential medication discrepancies, overlapping active ingredients and medication review suggestions.
- Allergies and intolerances.
- Health conditions and problems.
- Vaccination records.
- Body measurements, including height, weight and BMI.
- Vital signs.
- Laboratory results.
- Other available clinical observations.

Patients can select the five most recent measurements, ten most recent measurements or all available measurements per individual measurement or test type. This limit does not restrict selected prescriptions, patient-reported medications, allergies, conditions or vaccination records.

Available clinical dates, measurement values, units, originating healthcare record sources and relevant retrieval limitations are retained.

Patient identity and selected health information are included in the shared summary. Individual local dose history and private discrepancy notes are excluded, although summarized medication reconciliation concerns may be included.

### How the feature works

1. **Retrieve and consolidate:** The application retrieves authorized FHIR resources from connected healthcare record sources and incorporates patient-reported medication information.

2. **Review medications:** The patient reviews imported prescriptions, indicates current medication use, identifies potential discrepancies and adds medications or supplements missing from connected health records.

3. **Select health information:** In **My Health Information – SMART Health Link**, the patient selects the health information categories and measurement history to share and reviews the resulting preview.

4. **Confirm sharing:** The patient confirms the selected information before generating the health summary.

5. **Assemble the FHIR document:** The `ipsBundle()` function assembles an IPS-inspired FHIR R4 document Bundle containing a Composition, Patient resource and selected clinical resources. Imported prescriptions remain MedicationRequest resources, while patient-reported medications are represented as MedicationStatement resources. Applicable reconciliation concerns are represented through structured information and explanatory narratives.

6. **Encrypt and generate the SMART Health Link:** The `createHealthLink()` function generates a random 256-bit encryption key and uses the `jose` JavaScript library to encrypt the FHIR document before uploading it to the public SMART Health Link demonstration service. The application creates a SMART Health Link containing the retrieval URL and decryption key.

7. **Generate and share the QR code:** The `drawQr()` function uses the `qrcodejs` library to generate a scannable QR code that can be shared with healthcare professionals.

8. **Recipient reviews the information:** The recipient scans the QR code or opens the generated link using the SMART Health Link viewer. The recipient can review structured clinical information, explanatory narratives, originating healthcare record sources and selected medication reconciliation concerns.

A new QR code must be generated when the patient wishes to share updated information or different selections.

The implementation is located in [`index.html`](https://github.com/adhanson22/prescription-tracker/blob/Medication-Tracker-V2/index.html).

### Kill the Clipboard workflow

```mermaid
flowchart TD
    A["Connected healthcare records"] --> C["Patient medication review and reconciliation support"]
    B["Patient-reported medications and supplements"] --> C
    C --> D["Select health information and measurement history"]
    D --> E["Review preview and confirm sharing"]
    E --> F["Assemble and encrypt FHIR document"]
    F --> G["Generate SMART Health Link QR code"]
    G --> H["Healthcare professional reviews selected information and reconciliation concerns"]
    H --> I["Clinical verification and reconciliation as appropriate"]
```

*Figure 3. Patient-directed health information sharing and medication reconciliation workflow.*

### How the feature supports medication reconciliation

For example, a patient receiving care from two healthcare organizations may have an older prescription listed as active in one EHR and a potentially overlapping prescription in another. The patient may also take a prescription obtained from an external healthcare provider that does not appear in either connected record.

My Medication Manager allows the patient to compare the original prescriptions, indicate which medications they are taking, document potential discrepancies and add medications that are missing from the connected records.

When medications contain overlapping active ingredients but differ in strength or formulation, the application identifies a potential reconciliation concern rather than assuming that the products are interchangeable.

Older active prescriptions with unconfirmed current use may also be identified as medication review suggestions. These suggestions do not establish that a prescription has expired or should be discontinued.

Beyond reducing repeated information collection, the Kill the Clipboard feature brings potential medication reconciliation concerns to the attention of the receiving healthcare professional. By including explanatory indicators alongside original prescription records and patient-reported medication use, the shared summary helps clinicians identify medications that may require further review, clarification or reconciliation.

The patient can share this information through a single SMART Health Link QR code. The receiving healthcare professional can review the original prescription information, patient-reported use, additional medications and potential reconciliation concerns together.

This provides a more informed starting point for clinical verification than a traditional medication list alone, supports patient safety and preserves the original EHR records.

### How the feature reduces repeated information collection

Rather than relying entirely on patients to recall and manually transcribe their health information at each healthcare encounter, the application enables patients to retrieve, review and selectively share information that is already available electronically.

The intended benefits include:

- Reducing repetitive completion of medication and health history forms.
- Reducing reliance on patient memory and manual transcription.
- Improving visibility of medications prescribed across different healthcare organizations.
- Including medications and supplements that may not appear in connected EHR records.
- Bringing potential medication discrepancies and prescriptions requiring reconciliation review to the attention of healthcare professionals at the point of information sharing.
- Supporting medication reconciliation by communicating patient-reported use alongside original prescription information.
- Supporting patient safety by improving the visibility of potentially incomplete or inconsistent medication information.
- Providing healthcare professionals with a more organized and accessible starting point for clinical review.
- Supporting patient participation and control over the information they share.

These are intended benefits of the prototype rather than measured clinical outcomes.

### Current functionality and future improvements

| Currently implemented | Potential future improvements |
| --- | --- |
| Retrieval and consolidation of selected records from two synthetic healthcare sources. | Expanded connectivity to additional healthcare organizations and EHR platforms. |
| Patient-reported medications and medication reconciliation concerns. | More advanced and clinically validated medication reconciliation workflows. |
| Presentation of potential medication discrepancies and review suggestions within the shared health summary. | Authorized provider communication and integration of reconciliation concerns into clinical workflows. |
| Patient-directed information selection and measurement history filtering. | Enhanced consent management and sharing preferences. |
| Encrypted SMART Health Link and scannable QR code generation. | Production-grade sharing infrastructure with recipient access controls, expiration and revocation. |
| Recipient access to structured and narrative health information through a SMART Health Link viewer. | Authorized integration with receiving healthcare systems and clinical workflows. |

The current application does not automatically import information into a recipient's EHR, transmit discrepancy reports or alerts directly to healthcare professionals, or independently complete clinical medication reconciliation.

The shared summary follows an IPS-inspired structure and has not been formally validated for full International Patient Summary profile conformance. Current privacy and security limitations are described in Requirement 5.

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
