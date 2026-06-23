# MSF Diabetes Calculator — Project Overview

## 1. Purpose and scope

The MSF Diabetes Calculator is a clinical decision-support tool for managing **paediatric diabetic ketoacidosis (DKA)**. It is intended for use by clinicians working in MSF-supported facilities and calculates the fluid and insulin variables required to initiate treatment, in accordance with the **2024 MSF paediatric DKA guidelines**.

The tool is **not a diagnostic tool** — it assumes DKA has already been diagnosed and confirmed by the treating clinician. It is a calculation aid; all decisions about patient care remain the responsibility of the treating clinician. This is stated explicitly in the legal disclaimer that users must accept before each episode.

**Patient population:** Children aged 0–16 years, weight 2–150 kg.

---

## 2. Organisational context

| | |
|---|---|
| **Commissioning organisation** | Médecins Sans Frontières Foundation (`fondation.msf.fr`) |
| **Lead developer** | Dan Leach (`web@danleach.uk`) |
| **Client repository** | `github.com/dan-leach/msf-diabetes` |
| **API repository** | `github.com/dan-leach/msf-diabetes-api` |
| **Production URL** | `https://diabetes.msf.net` |

### Operational centres

The tool records which MSF operational centre and project a calculation was performed under. Currently configured centres are:

- Paris
- Amsterdam
- Geneva
- Barcelona-Athens
- Brussels
- West and Central Africa

Projects within each centre are configured server-side and may change over time without a client release.

---

## 3. System architecture

The system consists of two independently deployed components:

```
┌─────────────────────────────────────┐        ┌────────────────────────────────┐
│         CLIENT (PWA)                │        │         API + DATABASE         │
│  diabetes.msf.net                   │◄──────►│  api.msf.dka-calculator.co.uk  │
│  Vue 3 / Vite / vite-plugin-pwa     │        │  (separate repository)         │
│  Runs entirely in the browser       │        │  Stores encrypted records       │
└─────────────────────────────────────┘        └────────────────────────────────┘
```

### Client

A **Progressive Web App (PWA)** — it runs in the browser and can be installed on any device (phone, tablet, laptop) via the browser's native install prompt. Once installed and opened at least once with connectivity, it works fully offline. No app store is required.

### API

A separate backend server that the client communicates with. It is responsible for:
- Serving the application configuration (clinical thresholds, validation rules, centile data)
- Receiving and storing calculation records
- Receiving and storing offline calculation records when connectivity is restored
- Receiving user feedback submissions

The API has its own repository, versioning, changelog, and deployment pipeline. It is not covered in detail here.

### Database

The API writes to a database (`msfdiabetes_data_v0`) with three tables:

| Table | Purpose |
|---|---|
| `tbl_calculate` | Records from online calculations submitted via the API |
| `tbl_decrypt` | Decryption key material for patient-identifiable encrypted fields |
| `tbl_feedback` | User-submitted feedback |

---

## 4. Clinical logic

### 4.1 Severity classification

DKA severity is classified as **severe** or **standard** using one of two pathways, depending on the data available:

- Severe: pH < 7.1
- Standard: 7.1 ≤ pH < 7.3, or bicarbonate < 15 mmol/L
- Severe if any of: GCS ≤ 12, shock present, or respiratory support in use
- Standard otherwise

### 4.2 Calculated variables

| Variable | Description |
|---|---|
| **Severity** | Severe or standard (drives all downstream calculations) |
| **Bolus** | IV fluid resuscitation volume (mL), duration (minutes), rate (mL/hour), and optional drop rate (drops/minute) |
| **Fluid deficit** | Replacement volume (mL) over 48 hours at standard and high speed, with corresponding rates and optional drop rates |
| **Maintenance** | Daily maintenance volume and hourly rate based on weight |
| **Bag speeds** | Combined deficit + maintenance rates across three glucose threshold bands, for standard and severe protocols |
| **IV insulin rate** | Continuous infusion rate in Units/hour (when syringe pump available) |
| **IM insulin dose** | Single dose in Units given 2-hourly (when syringe pump unavailable) |

### 4.3 Clinical thresholds and caps

All thresholds are server-configured and can be updated without a client release.

**Key thresholds (current values):**

| Parameter | Value |
|---|---|
| Patient age range | 0–16 years |
| Weight range | 2–150 kg |
| Weight cap for calculations | 75 kg |
| pH severe threshold | < 7.1 |
| pH diagnostic threshold | < 7.3 |
| Bicarbonate diagnostic threshold | < 15 mmol/L |
| GCS severe threshold | ≤ 12 |
| GCS no-bolus threshold | ≤ 7 |
| Severe deficit percentage | 10% |
| Standard deficit percentage | 7.5% |
| Deficit replacement duration | 48 hours |
| Bolus volume | 10 mL/kg |
| Bolus duration (shock) | 15 minutes |
| Bolus duration (no shock) | 60 minutes |
| Insulin rate (≥2 years) | 0.1 Units/kg/hour |
| Insulin rate (<2 years) | 0.05 Units/kg/hour |
| Insulin IM dose (≥2 years) | 0.2 Units/kg |
| Insulin IM dose (<2 years) | 0.1 Units/kg |

**Absolute output caps** — applied regardless of weight to prevent extreme values:

| Output | Cap |
|---|---|
| Bolus volume | 750 mL |
| Glucose bolus | 150 mL |
| Severe deficit volume | 7,500 mL |
| Standard deficit volume | 5,625 mL |
| Maintenance volume | 2,600 mL/day |
| IV insulin rate (0.1 dose) | 7.5 Units/hour |
| IV insulin rate (0.05 dose) | 3.75 Units/hour |
| IM insulin dose (0.2 dose) | 15 Units |
| IM insulin dose (0.1 dose) | 7.5 Units |

### 4.4 Weight centile limits

The tool checks the entered weight against WHO/MSF growth-chart data (+/-2 SD for age and sex) stored in the config. If the weight is outside this range:
- The clinician is warned and must explicitly confirm the override before proceeding
- The override and the reason (if use2SD was applied) are recorded in the audit trail

---

## 5. Data flow

### 5.1 Episode types

Each calculation is tagged as one of two episode types:

| Type | Purpose |
|---|---|
| `real` | Genuine clinical episode — data is stored and counted |
| `test` | Training, testing, or demonstration — data may be stored but is flagged |

### 5.2 Online mode

```
User completes form  →  Client validates locally  →  POST to API
→  API validates + calculates  →  Response returned to client
→  Guidance and calculations displayed  →  Record stored in database
```

### 5.3 Offline mode

When the API cannot be reached (timeout or network failure), the client falls back to a fully local calculation pipeline:

```
User completes form  →  Local validation (validate.js)
→  Weight centile check  →  Clinical calculations (calculateVariables.js)
→  Patient-identifiable fields encrypted (AES-256-GCM + RSA public key)
→  Encrypted record + non-identifiable metadata stored in localStorage
→  Guidance and calculations displayed to clinician
```

When connectivity is restored (detected on next app load or page navigation), stored records are automatically uploaded to the API and removed from localStorage. The clinician is notified by a toast notification on successful sync, or by a dialog on failure.

### 5.4 Configuration caching

The application configuration (clinical thresholds, validation rules, centile data) is fetched from the API on startup and cached by the service worker for up to 30 days. This means the app remains fully functional offline even after the cache expires in terms of calculations — though the cached config values will be used until the next successful fetch.

---

## 6. Privacy and data handling

### 6.1 Data classification

The payload submitted per episode contains two categories of data:

**Non-identifiable (stored in plaintext):**
- Episode type (real/test)
- Operational centre and project
- Equipment availability flags
- App version and client user-agent
- Timestamp
- Weight limit override flags

**Potentially identifiable (encrypted before storage):**
- Patient sex
- Patient age (truncated to 2 decimal places before encryption)
- Weight
- Glucose, ketones, pH, bicarbonate
- GCS, shock, respiratory support
- Calculation outputs

### 6.2 Encryption

Patient-identifiable fields are encrypted using a **hybrid encryption scheme**:
- The data is encrypted with **AES-256-GCM** (symmetric, with a randomly generated key per record)
- The AES key is itself encrypted with the server's **RSA public key** (2048-bit)
- Only the server holds the RSA private key and can decrypt records

This means that even if client-side localStorage is inspected or a network packet is intercepted, the patient data cannot be read without the server's private key.

### 6.3 Audit trail

Every episode — online or offline — is assigned a unique **audit ID** (base-62 encoded, 10 characters, generated client-side for offline records). This ID is:
- Displayed to the clinician after a successful calculation
- Stored in the database alongside the record
- Used to reference the episode if a feedback report is submitted

---

## 7. Versioning

Three version numbers are maintained independently:

| Component | Current version | Notes |
|---|---|---|
| Client application | 0.6 | The Vue/Vite frontend |
| API | 0.6 | The backend server (separate repo) |
| Offline calculator | 0.6 | The client-side calculation pipeline |

The offline calculator version is tracked separately because a mismatch between it and the API version could produce different results for the same inputs — this is relevant for audit and clinical governance purposes.

Version history is maintained in changelogs:
- Client: `github.com/dan-leach/msf-diabetes/wiki/Changelog`
- API: `github.com/dan-leach/msf-diabetes-api/wiki/Changelog`

---

## 8. Environments

| Environment | Client URL | API URL | Config source |
|---|---|---|---|
| Local development | `localhost:5000` | — | `public/config.json` (static local file) |
| Development/staging | TBC | `dev-api.msf.dka-calculator.co.uk` | Live dev API |
| Production | `diabetes.msf.net` | `api.msf.dka-calculator.co.uk` | Live production API |

The `underDevelopment` flag in `fetchConfig.js` controls whether a production build targets the dev or production API. This must be set to `false` before any production release.

---

## 9. Service worker and PWA behaviour

The app registers a service worker on first load. Key behaviours:

- **Precaching:** All app assets (HTML, JS, CSS, images) are cached on install. The app shell loads instantly on subsequent visits regardless of connectivity.
- **Auto-update:** When a new version is deployed, the service worker detects the change and reloads the client automatically — no manual refresh required by the user.
- **Config caching:** The API config endpoint is cached with a stale-while-revalidate strategy (30-day maximum). Users always see a fast response; the cache is updated in the background.
- **Installability:** The app meets PWA installability criteria. Users on Android, iOS, and desktop can install it as a standalone app. A custom install prompt is shown within the app interface.

---

## 10. Governance considerations

### 10.1 Clinical disclaimer

Users must explicitly accept the following disclaimer before every episode:

> *"Decisions about patient care remain the treating clinician's responsibility."*

This is validated server-side as well as client-side — a calculation cannot be completed without `legalAgreement: true` in the payload.

### 10.2 Audit capability

All real-episode calculations are logged in the database with:
- Audit ID (unique per episode)
- Timestamp
- Operational centre and project
- App and API version numbers
- Client user-agent
- Episode type flag

Patient-identifiable clinical data is stored in encrypted form alongside a separate decryption record, allowing authorised personnel with server access to retrieve the full record if required (e.g. for clinical audit or incident review).

### 10.3 Test vs real episode separation

The `episodeType` field (`real` / `test`) is validated and stored per episode. This allows test and training activity to be separated from genuine clinical usage in any audit or usage analysis.

### 10.4 Offline data integrity

Offline calculations use the same validation and calculation logic as the online pathway but run entirely client-side. Records are encrypted before local storage and uploaded to the server at the earliest opportunity. The offline calculator version is recorded per episode to allow any version-specific issues to be identified retrospectively.

### 10.5 Configuration governance

Clinical thresholds, validation bounds, and centile data are all server-managed via the config endpoint. Changes to these values do not require a client release and take effect as soon as the updated config is fetched (within the 30-day cache window). Any changes to clinical parameters should be reviewed and approved by the relevant clinical authority before deployment to the production API.

---

## 11. Known limitations

- **Age range:** The tool is validated for patients aged 0–16 years. It will not accept inputs outside this range.
- **Weight range:** Absolute bounds are 2–150 kg. Calculations are capped at 75 kg regardless of actual weight.
- **Single guideline version:** The tool implements one fixed version of the MSF DKA protocol. It does not support alternate protocols or local adaptations.
- **No diagnostic support:** The tool does not assist with diagnosing DKA — it assumes a confirmed diagnosis.
- **Glucose unit:** The tool accepts glucose in either mg/dL or mmol/L but the unit must be explicitly selected by the user.
- **Offline sync dependency:** Offline records remain in the device's localStorage until the device goes online and the app is opened. If the device is lost, reset, or the browser data is cleared, unsynced records will be permanently lost.
