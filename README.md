# Infusion-Prep

**Review the labs that matter before an infusion.**

Infusion-Prep is a browser-based SMART on FHIR educational app for infusion nurses. It brings relevant lab results and their dates into one view to support pre-infusion review. The dashboard lets the nurse select an infusion treatment, review relevant results and see available lab trends. Zometa is the verified end-to-end credential example.

- **[Open Infusion-Prep](https://cpvict171-2.github.io/Infusion-Prep/)**
- [Launch the verified demo patient directly](https://cpvict171-2.github.io/Infusion-Prep/launch.html?iss=https%3A%2F%2Flaunch.smarthealthit.org%2Fv%2Fr4%2Fsim%2FWzMsImM4NmM0MDBlLWZmODgtYTFlMy0yZTIzLWNhYTRkODMxMWY0NyIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0%2Ffhir)
- [Launch with the general sandbox patient picker](https://cpvict171-2.github.io/Infusion-Prep/launch.html)
- [Repository and source for the deployed version](https://github.com/cpvict171-2/Infusion-Prep/tree/credential-prep)

> Educational demonstration using synthetic data only. This app displays information for review; it does not determine whether medication administration is safe or appropriate.

## Launch instructions

| Setting | Value |
| --- | --- |
| Starting URL | [Open Infusion-Prep](https://cpvict171-2.github.io/Infusion-Prep/) |
| Direct demo launch | [Launch the verified demo patient](https://cpvict171-2.github.io/Infusion-Prep/launch.html?iss=https%3A%2F%2Flaunch.smarthealthit.org%2Fv%2Fr4%2Fsim%2FWzMsImM4NmM0MDBlLWZmODgtYTFlMy0yZTIzLWNhYTRkODMxMWY0NyIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0%2Ffhir) |
| Sandbox | SMART Health IT R4 (`launch.smarthealthit.org`) |
| Launch mode | Patient standalone (simulator launch type `3`) |
| Demo patient | Herschel Hans Greenfelder (synthetic sandbox record) |
| Configuration | No settings, personal credentials or account registration required. The demo link supplies a sandbox-generated FHIR server URL that preselects the test patient. |

### Try the app

1. Open the starting URL in a fresh browser tab and click **Start demo**. (If a previous session is still displayed, choose **Sign out** first.) The launch page redirects to the SMART sandbox. The direct demo launch above also works.
2. Confirm that **Mr. Herschel Hans Greenfelder** is selected on Patient Login and click **Login**. This is a demonstration login, not a real patient's account.
3. Review the permissions on Authorize App Launch and click **Approve**.
4. The browser returns to **Infusion-Prep**. Confirm the selected patient, choose **Zometa** in the infusion treatment selector, and locate the **Zometa lab review** panel.
5. Review the serum or plasma calcium and creatinine rows, including their date and units. On December 24, 2026, this flow returned these results from the sandbox:

   | Lab | Displayed value | Original value | Date displayed |
   | --- | --- | --- | --- |
   | Calcium | 9.8 mg/dL | 9.79 mg/dL | 2026-07-13 |
   | Creatinine | 3.3 mg/dL | 3.2645 mg/dL | 2026-07-13 |

   These are retrieved synthetic observations, not values hardcoded into the app. Displayed numeric results, including Recent results, are rounded to one decimal place except blood pressure, which is displayed in whole numbers; expand **Original value** to read the exact source quantity. Trend labels and the rounded-values list use one decimal place, while the plotted positions and **Original values** use the recorded quantities. The lookback window moves with the current date; results may change or become too old to display.
6. Scroll to **Lab trends** to view trend charts when at least two comparable dated results exist. Select another treatment from the selector to see its lab list and any available data (a sandbox record may not include those tests).
7. Click **Sign out** to clear the browser session and return to the starting screen. To see the missing-result behavior, use the general launch link above and select another synthetic patient, such as Albertina Klocko, whose Zometa results were not in the window when tested.

If a request fails, sign out and reopen the first link. The sandbox can change or reset its sample records; if the preselected test patient is unavailable, the general launch link still opens the sandbox patient picker.

## Requirement 1: Working app and clear purpose

- **Intended users:** Infusion nurses reviewing patient lab results before a scheduled infusion.
- **Problem:** Relevant lab results may be scattered across a patient's record. A nurse needs to know which results were recorded and how recent they are.
- **Workflow:** Sign in, confirm the selected patient, choose the infusion treatment, and review the relevant lab cards and available trends. Values, units and dates are displayed together, with a message when matching results are not available.
- **Changes beyond the starter:** The starter workflow reads the authorized patient's demographics and general observations. Infusion-Prep adds treatment-specific LOINC codes to the existing observation request, filters the returned results by date and status, and presents the latest matching values in a nurse-focused dashboard. The treatment selector, lab cards and comparable-unit trend charts are additions beyond the starter app.
- **Scope:** The treatment selector also includes magnesium sulfate, iron infusion, and RBC transfusion. Zometa is the primary credential walkthrough with a verified positive sandbox case; the other treatment filters were tested using synthetic fixtures. The displayed time windows are demonstration settings, not clinical eligibility rules. Trends appear only when at least two comparable dated results exist.

## Requirement 2: FHIR data retrieval and use

The app connects to the SMART Health IT **FHIR R4** sandbox and reads data using the authorized FHIR client. All requests are read-only.

| FHIR resource | Request (GET) | How the response is used |
| --- | --- | --- |
| Patient | `Patient/{patientId}` through `client.patient.read()` | Patient display name, gender, birth date and calculated age. |
| Observation | `Observation?patient={patientId}&code={comma-separated LOINC tokens}` | A search for observations belonging to the selected patient and matching the configured lab and vital-sign codes. |

For example, an Observation search restricted to the two relevant lab codes would be:

```text
GET Observation?patient={patientId}&code=http://loinc.org|17861-6,http://loinc.org|2160-0
```

The actual app also requests the other supported treatment lab codes below, height, blood pressure, HDL and LDL in the same search. It uses `URLSearchParams` to encode the query, `flat: true` to collect resources from search bundles, and `pageLimit: 0` to follow all available pages.

| Treatment example | Observation code (LOINC) | Display window |
| --- | --- | --- |
| Zometa: serum or plasma calcium | [17861-6](https://loinc.org/17861-6/) | Past six calendar months |
| Zometa: serum or plasma creatinine | [2160-0](https://loinc.org/2160-0/) | Past six calendar months |
| Magnesium sulfate: magnesium | 19123-9 | Past 7 days |
| Iron infusion: ferritin | 2276-4 | Past month |
| RBC transfusion: CBC and platelets | CBC panel 58410-2 or 57021-8; WBC 6690-2; RBC 789-8; Hgb 718-7; Hct 4544-3; platelets 777-3 | Past 4 days |
| RBC transfusion: type and screen | 34532-2 | Past 4 days |

**How resources relate:** An Observation references the Patient resource through its `subject`. The SMART context's patient ID determines whose observations are requested. The LOINC code identifies which test was recorded. The app selects matching results using `effectiveDateTime` and accepts final, amended or corrected results within the window. It displays each latest result independently using `valueQuantity.value`, `valueQuantity.unit` or the coded unit, and the effective date. Displayed numeric treatment and recent result values are rounded to one decimal place for readability, except blood pressure, which is displayed in whole numbers. The unrounded value remains expandable. Neither the original resource nor the date/status filtering is changed.

Code to review in [index.html](https://github.com/cpvict171-2/Infusion-Prep/blob/credential-prep/index.html):

- `loadRecord()`: obtains the authorized client and reads the Patient.
- `readObservations()`: makes the patient-specific Observation request using the configured codes.
- `showZometaLabs()`: filters and selects the most recent eligible calcium and creatinine.
- `showTreatment()` and `treatmentRows()`: switch the treatment-specific view and display relevant lab observations or panel components.
- `showTrends()` and `trendSeries()`: group dated numeric results by comparable coded units and render charts when there are two or more distinct timestamps.
- `showResult()`: displays values and dates in the labeled result rows.

## Requirement 3: SMART workflow and settings

The app uses the [SMART on FHIR JavaScript client library](https://docs.smarthealthit.org/client-js/) (`fhirclient` version 3.0.1), loaded from jsDelivr.

| Component | Configuration and purpose |
| --- | --- |
| Launch type | Standalone patient launch. The app starts in `launch.html`, independent of an EHR. The simulator type `3` is encoded in `launchOptions`. The demo link supplies a launcher-generated issuer configured for the synthetic patient; the normal link uses the default issuer and patient picker. |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. The library discovers SMART authorization and token endpoints from the server's `.well-known/smart-configuration`. |
| Client ID | `my_web_app` is the public identifier of the app. It is neither a client secret nor an access token. The app does not require an embedded client secret. |
| Redirect URI | `index.html`, resolved to `https://cpvict171-2.github.io/Infusion-Prep/index.html`. The authorization server must accept this return URL; it tells the server where to deliver the authorization response. |
| Starting authorization | [`launch.html`](https://github.com/cpvict171-2/Infusion-Prep/blob/credential-prep/launch.html) calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The library discovers the endpoints, manages state and PKCE when supported, then redirects the browser to the authorization server. |
| Completing authorization | [`index.html`](https://github.com/cpvict171-2/Infusion-Prep/blob/credential-prep/index.html) calls `FHIR.oauth2.ready()` after return. The library checks authorization state, exchanges the one-time authorization code at the token endpoint (including the PKCE verifier when used), and makes the access token and patient context available through a FHIR client. |

### Requested scopes

| Scope | Why it is requested |
| --- | --- |
| `launch/patient` | Requests the selected patient's context in the standalone flow. |
| `openid` | Requests authentication of the signed-in user through OpenID Connect. |
| `fhirUser` | Requests the signed-in user's FHIR identity. |
| `patient/Patient.read` | Read the authorized patient's demographic record. |
| `patient/Observation.read` | Read observations for that patient, including relevant labs. |

The scopes are **requests**, not guarantees. The authorization server controls the granted permissions. The app does not request write scopes. PKCE (Proof Key for Code Exchange) helps protect the authorization-code exchange; the SMART library's default is to use it when supported.

### Authorization and retrieval flow

```mermaid
sequenceDiagram
    actor U as Infusion nurse (demo user)
    participant L as launch.html
    participant A as SMART sandbox authorization server
    participant I as index.html
    participant F as FHIR R4 server

    U->>L: Open Infusion-Prep
    L->>A: authorize() with client ID, scopes, redirect URI
    A-->>U: Patient Login and authorization screen
    U->>A: Login and Approve
    A-->>I: Redirect with authorization code and state
    I->>A: ready() exchanges code for token
    A-->>I: Access token and patient context
    I->>F: GET Patient for selected patient
    F-->>I: Patient resource
    I->>F: GET Observation filtered by patient and codes
    F-->>I: Matching Observation resources
    I->>I: Filter dates/status and select latest labs
    I-->>U: Patient details and lab review
```

The authorization code is not a lab result. It is exchanged for an access token; the token authorizes the subsequent FHIR requests. The selected patient ID ties the query to that person's record.

## Requirement 4: Accurate and understandable information

| What the user sees | Meaning |
| --- | --- |
| Lab value, units and date | The latest matching observation that met the display filters. Displayed numeric results, including Recent results, are rounded to one decimal place for display only, except blood pressure, which is shown in whole numbers; expand Original value for the exact quantity supplied by the server. |
| No matching result in this window | No returned observation meets the lab code, date and status filters. It does not prove the lab was never collected or that the patient has a normal result. |
| Not recorded | The matching resource lacks a usable numeric value, or the general result/field is unavailable. |
| Couldn't load the sandbox results | The request failed; this is different from a successful response with no matching results. |
| Couldn't sign you in / couldn't load patient details | Sign-in or patient retrieval failed; retry the launch. |

Each treatment panel matches configured LOINC codes within its display window. Panel results indicate a matching record, not a complete CBC or a valid type-and-screen specimen. Individual results may come from different draws. Numeric trend charts require at least two distinct dated values in comparable units; conflicting values at the same timestamp are omitted. Trends are not predictions or evidence of measurements between draws. The app does not interpret abnormal values, check every possible lab code or establish medication eligibility. The user must review the source record and clinical protocol.

## Requirement 5: Responsible development

- **Test data:** SMART Health IT R4 synthetic patient records only. The verified demo patient was found using the sandbox's patient browser; no real patient information was used or created.
- **Access:** Patient-scoped, read-only FHIR requests. The app does not create, update or delete records.
- **Secrets:** The public app identifier is not a secret. The SDK manages temporary authorization state and access tokens in the browser session; the Sign out action clears session storage for the app's origin. No passwords, client secrets, access tokens or live authorization codes should be committed to GitHub or shown in the recording.
- **Limitations:** Educational sandbox only, dependent on the sample data and availability of the SMART sandbox. The app is not an approved clinical decision-support or medication clearance tool. It is not connected to a production EHR.

## Requirement 6: Kill the Clipboard

**Requirement 6: Not applicable.** Infusion-Prep is a nurse-focused app; it does not implement a patient-facing IPS summary, SMART Health Link or QR sharing workflow. Importing outside laboratory results through a compatible patient-authorized sharing mechanism is a future feature.

## Source files

| File | Purpose |
| --- | --- |
| [launch.html](https://github.com/cpvict171-2/Infusion-Prep/blob/credential-prep/launch.html) | SMART configuration and initiation of authorization. |
| [index.html](https://github.com/cpvict171-2/Infusion-Prep/blob/credential-prep/index.html) | Callback, authorized requests, filtering, missing-data handling and display. |
| [health.html](https://cpvict171-2.github.io/Infusion-Prep/health.html) | Static hosting check (not an authorization or data retrieval test). |

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [SMART JavaScript client documentation](https://docs.smarthealthit.org/client-js/)
