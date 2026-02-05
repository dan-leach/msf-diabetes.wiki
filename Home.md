# MSF Diabetes Calculator

A web application for calculating treatment parameters for the management of paediatric diabetes in line with MSF guidance (2024).

All patient identifiable data is processed on the client device. Only anonymised data is transmitted to the server. See the [privacy policy](https://msf.dka-calculator.co.uk/privacy-policy).

This client is designed to be used with MSF Diabetes Calculator API, see repository https://github.com/dan-leach/msf-diabetes-api.

See updates to this repo in the [changelog](https://github.com/dan-leach/msf-diabetes/wiki/Changelog).

## Client application

The client is a single page application served from `https://msf.dka-calculator.co.uk`. It is designed using the Vue 3 JavaScript framework (Composition API). The client application is found in the repository under `src/`. The dependencies are listed in `package.json`. On deployment the application is minified using a build step to improve performance at runtime.

### Views structure
The view files are single-file Vue components. The main application shell is in `src/App.vue`, which includes the header and footer components from `src/components` and renders the current view via <router-view>. The main user flow is managed by the Vue Router, with views located in `src/views`. The typical user progression is:

* Start / Welcome: `src/views/Start.vue`
* Legal Disclaimer: `src/views/FormDisclaimer.vue`
* Patient Details: `src/views/FormPatientDetails.vue`
* Clinical Details: `src/views/FormClinicalDetails.vue`
* Equipment Availability: `src/views/FormEquipmentAvailability.vue`
* Weight Safety Limit Override Confirmation: `src/views/FormOverrideConfirm.vue` (only shown if applicable)
* Generating Care Pathway: `src/views/Generate.vue`
* Guidance: `src/views/Guidance.vue`
* 404 / Not Found: `src/views/404.vue`

A separate page exists for the privacy policy: `src/views/PrivacyPolicy.vue`, which can be accessed outside the main flow.

### Data handling
Data management and business logic are primarily handled in the 'src/assets` directory:

* Data entry and validation: `src/assets/data.js` manages the main data store and includes client-side validation logic. `src/assets/validate.js` provides additional validation functions.
* API communication: `src/assets/api.js` handles communication with the backend API, sending anonymised data and receiving calculation results.
* Calculation logic: `src/assets/calculateVariables.js` contains functions for performing calculations on the client side as needed.
* Audit and episode tracking: `src/assets/generateAuditId.js` is used to generate unique audit/episode IDs for each session.
* Configuration and offline support: `src/assets/fetchConfig.js` retrieves configuration data, and `src/assets/offlineCalculator.js` provides offline calculation capabilities.
* Weight safety checks: `src/assets/checkWeightWithinLimit.js` ensures patient weights are within safe limits before proceeding.

Data is only transmitted to the API at the final step, after all validation checks have passed. The API response is then integrated back into the client data store for display and further processing.

## API

The API is served from https://api.msf.dka-calculator.co.uk/ and is maintained in a separate repository: [https://github.com/dan-leach/msf-diabetes-api]. The API is responsible for:

* Validating and performing calculations on input variables
* Generating unique episode IDs
* Inserting audit variables into the SQL database
* Returning calculation results and episode IDs to the client
