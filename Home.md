# MSF Diabetes Calculator

A web application for calculating treatment parameters for the management of paediatric diabetes in line with MSF guidance (2024).

All patient identifiable data is processed on the client device. Only anonymised data is transmitted to the server. See the [privacy policy](https://msf.dka-calculator.co.uk/privacy-policy).

This client is designed to be used with MSF Diabetes Calculator API, see repository https://github.com/dan-leach/msf-diabetes-api.

See updates to this repo in the [changelog](https://github.com/dan-leach/msf-diabetes/wiki/Changelog).

## Client application

The client is a single page application served from `https://msf.dka-calculator.co.uk`. It is designed using the Vue 3 JavaScript framework (Composition API). The client application is found in the repository under `src/`. The dependencies are listed in `package.json`. On deployment the application is minified using a build step to improve performance at runtime.

### Views structure
The view files are single-file Vue components. The main application shell is in `src/App.vue`, which includes the header and footer components from `src/components` and renders the current view via <router-view>. The main user flow is managed by the Vue Router, with views located in `src/views`. The typical user progression is:

Start / Welcome: [Start.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Legal Disclaimer: [FormDisclaimer.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Patient Details: [FormPatientDetails.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Clinical Details: [FormClinicalDetails.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Equipment Availability: [FormEquipmentAvailability.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Weight Safety Limit Override Confirmation: [FormOverrideConfirm.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (only shown if applicable)
Generating Care Pathway: [Generate.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Guidance: [Guidance.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
404 / Not Found: [404.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
A separate page exists for the privacy policy: [PrivacyPolicy.vue](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), which can be accessed outside the main flow.

Data handling
Data management and business logic are primarily handled in the [assets](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) directory:

Data entry and validation: [data.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) manages the main data store and includes client-side validation logic. [validate.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) provides additional validation functions.
API communication: [api.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) handles communication with the backend API, sending anonymised data and receiving calculation results.
Calculation logic: [calculateVariables.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) contains functions for performing calculations on the client side as needed.
Audit and episode tracking: [generateAuditId.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) is used to generate unique audit/episode IDs for each session.
Configuration and offline support: [fetchConfig.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) retrieves configuration data, and [offlineCalculator.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) provides offline calculation capabilities.
Weight safety checks: [checkWeightWithinLimit.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) ensures patient weights are within safe limits before proceeding.
Data is only transmitted to the API at the final step, after all validation checks have passed. The API response is then integrated back into the client data store for display and further processing.

## API

The API is served from `https://api.msf.dka-calculator.co.uk/` which is in a separate repository at <https://github.com/dan-leach/msf-diabetes-api>. The various functions of the API include validating and performing calculations on the input variables, generating unique episode IDs, inserting audit variables into the SQL database and returning the calculations and episode IDs to the client.
