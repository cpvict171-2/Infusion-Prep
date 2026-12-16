# Infusion-Prep

Infusion-Prep is a SMART on FHIR sandbox app for infusion nurses. Its Zometa lab review groups the latest matching serum or plasma calcium and creatinine results from the past six months. The starter app showed patient demographics and general observations. This review version adds treatment-specific lab views.

## Launch the app

1. Open [Infusion-Prep on GitHub Pages](https://cpvict171-2.github.io/Infusion-Prep/launch.html).
2. In the SMART Health IT R4 sandbox, select a synthetic patient and approve the requested access if prompted. This is a standalone launch. The launch page supplies the settings, so no values need to be entered into a launcher.
3. After sign-in, GitHub Pages opens Infusion-Prep and displays the selected patient and the Zometa lab review. Choose another treatment from the **Treatment** dropdown to switch views. If that patient has no matching recent results, the lab rows display a missing-result message.

The three added treatment options are on the review branch and are not on the existing public Pages deployment. The Pages deployment must serve the same revision shown in the recording. Test the steps above in a fresh browser session before recording.

## FHIR data

In `index.html`, `client.patient.read()` retrieves the current Patient resource. `readObservations()` searches Observation using the authorized patient ID and the configured LOINC codes. The patient search parameter ties the results to that patient's record.

The Zometa section looks for serum or plasma calcium (17861-6) and creatinine (2160-0). `showZometaLabs()` applies the six-month window and displays each latest matching Observation's value, units when supplied, and recorded date. [Calcium code](https://loinc.org/17861-6/) · [Creatinine code](https://loinc.org/2160-0/)

| Treatment | Observations | Display window |
| --- | --- | --- |
| Zometa | Calcium (17861-6), creatinine (2160-0) | Six calendar months |
| Magnesium sulfate | Serum or plasma magnesium (19123-9) | Seven days |
| Iron infusion | Serum or plasma ferritin (2276-4) | One calendar month |
| RBC transfusion | CBC panel (58410-2 or 57021-8), WBC (6690-2), RBC count (789-8), hemoglobin (718-7), hematocrit (4544-3), platelets (777-3), type and screen panel (34532-2) | Four days |

The selector reuses the signed-in patient's Observation results. The additional views use the latest matching final, amended, or corrected Observation by FHIR effective date. They support the listed LOINC-coded Observation records or embedded CBC components; other codes or report-only formats may not appear. CBC and type-and-screen panel rows indicate that a matching panel record exists, not that the panel is complete or a specimen is valid. Individual CBC values can come from different draws. No card indicates clinical clearance.

### Lab trends

The signed-in review charts a lab only when there are at least two comparable numeric observations at different times in the selected treatment’s window. Units are kept separate and are not converted. Conflicting values for the same timestamp are omitted from a trend. The expandable values list shows the recorded values and dates for plotted points. A missing chart is not evidence that a test was not performed.

## SMART authorization

- **Launch type and issuer.** The standalone launch starts in `launch.html`. For a direct launch, the app constructs the issuer URL for the SMART Health IT R4 patient simulator. The SMART JavaScript client uses the issuer to discover the sandbox's authorization and token endpoints.
- **Client ID.** `my_web_app` is the sandbox's public app identifier. The app does not embed a client secret.
- **Scopes.** `launch/patient` requests patient context. `openid` and `fhirUser` request sign-in identity. `patient/Patient.read` and `patient/Observation.read` request read access for that patient. The authorization server determines which requested scopes it grants.
- **Redirect URI.** `index.html` resolves to the deployed app's callback URL. It must match the redirect configuration accepted by the authorization server.
- **Authorize and retrieve.** `FHIR.oauth2.authorize()` sends the browser to the sandbox. The sandbox selects a patient and redirects back with an authorization code. `FHIR.oauth2.ready()` handles the callback and exchanges the code for an access token. The resulting client has patient context and uses the token to retrieve FHIR data. [SMART JavaScript client](https://docs.smarthealthit.org/client-js/api.html)

## Missing data and limitations

A lab row reports when there is no matching result in the six-month window. An unavailable numeric value is shown as “Not recorded.” A request failure displays a separate error. The Zometa view uses the two specified LOINC codes and dated final, amended, or corrected results. It does not cover every possible lab code or result format. The window is a demo display setting. Clinical decisions require review of the source record and local protocol.

## Responsible development

The app is for synthetic sandbox data. The SMART client manages transient authorization state in the browser session and sign-out clears session storage for this origin. Keep access tokens, authorization codes, credentials, and secrets out of the repository, README, and recording.

## Requirement 6

Requirement 6: Not applicable
