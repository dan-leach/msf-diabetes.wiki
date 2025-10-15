# MSF Diabetes Calculator

A web application for calculating treatment parameters for the management of paediatric diabetes in line with MSF guidance (2024).

All patient identifiable data is processed on the client device. Only anonymised data is transmitted to the server. See the [privacy policy](https://msf.dka-calculator.co.uk/privacy-policy).

This client is designed to be used with MSF Diabetes Calculator API, see repository https://github.com/dan-leach/msf-diabetes-api.

See updates to this repo in the [changelog](https://github.com/dan-leach/msf-diabetes/wiki/Changelog).

## Client application

The client is a single page application served from `https://msf.dka-calculator.co.uk`. It is designed using the Vue 3 JavaScript framework (Composition API). The client application is found in the repository under `src/`. The dependencies are listed in `package.json`. On deployment the application is minified using a build step to improve performance at runtime.

### Views structure

TBC

### Data handling

TBC

## API

The API is served from `https://api.msf.dka-calculator.co.uk/` which is in a separate repository at <https://github.com/dan-leach/msf-diabetes-api>. The various functions of the API include validating and performing calculations on the input variables, generating unique episode IDs, inserting audit variables into the SQL database and returning the calculations and episode IDs to the client.
