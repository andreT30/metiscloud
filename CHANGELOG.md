# Changelog

Public distribution changes start with this baseline. See [VERSION](VERSION)
for the bundled application version and the [upgrade guide](docs/upgrade.md)
before updating an installation.

## 26.12.23.05 - Auto Update

### Modified

- **Auto Update** replaces the GitHub updates tab. A single **Apply update**
  action starts the reviewed manager and application work in the background,
  with current-stage progress and run details.
- Auto Update stops before applying application changes if the plan differs
  from the approved review. Manual preparation remains available in **Upload ZIP**.
- **View update log** includes expandable worker details and sanitized diagnostic
  copy/download actions.

### Documentation

- Updated the upgrade guide for Auto Update approval, plan changes and manual
  fallback.

Review [Upgrade](docs/upgrade.md) before applying this release.

## 26.12.23.03 - Update workflows and Daily Cost filtering

### Added

- Compartment filtering in Daily Cost.

### Modified

- Separate **GitHub updates** and **Upload ZIP** tabs, with progress and details
  for the selected update run.
- Update approvals pause while nightly data ingestion is running and become
  available after it finishes.

### Documentation

- Updated upgrade guidance for the separate update tabs and ingestion guard;
  added Daily Cost filtering guidance.

Review [Upgrade](docs/upgrade.md) before applying this release.

## 26.12.22.05 - Update availability indicator

### Modified

- The green update-availability icon appears on its own row above the
  notification bell.

Review [Upgrade](docs/upgrade.md) before applying this release.

## 26.12.22.04 - Unified update diagnostics

### Modified

- Prepared-update diagnostics present a unified run history without a separate
  diagnostics filter.

Review [Upgrade](docs/upgrade.md) before applying this release.

## 26.12.22.03 - Prepared update preview

### Added

- Administrator preview of prepared GitHub updates, including signed release
  discovery, preparation status, diagnostics and separate manager/application
  approval controls in Import & Deploy. Discovery starts disabled; complete
  target configuration and verification before enabling it.

### Modified

- INITIAL prepares scoped outbound GitHub HTTPS access by default, with
  `--skip-github-https` available when that access is not wanted.

### Documentation

- Clarified prepared-update preview status and the INITIAL networking option.

Review [Upgrade](docs/upgrade.md) before applying this release. Manual upload and
CLI UPDATE remain available independently of GitHub discovery.

## 26.12.21.04 - Connected tenancies and managed forecasts

### Added

- OCI connection onboarding for commercial and OC19 sovereign tenancies, with
  per-capability tests and independently enabled collection.
- **Credentials Management** for creating, registering and rotating OCI signing
  credentials, and **FOCUS report sources** for managing billing feeds separately
  from inventory connections.
- Guided **Forecasts and insights** setup, background progress and retry controls,
  and optional recurring refresh. Organization forecasts group ingested tenancies
  by currency without combining currencies.
- Shared MCP access to approved analytical datasets, with **MCP Settings** for
  policy and dataset approvals and **MCP Status** for request and usage inspection.
- Administrator **Regression Tests** for saved question suites, repeated
  conversations, model comparisons and result inspection.
- Browser-saved inventory views and expandable compartment/resource topology
  diagrams with searchable relationship results.

### Modified

- Refreshed application navigation, page layouts, themes, date controls and
  dialogs, with configuration areas available as individual destinations.
- Home includes a subscription carousel and a whole-month forecast combining
  settled costs with clearly identified estimates.
- Forecast views distinguish settled actuals, recent estimates and future
  predictions, with managed method selection for each horizon.
- Nightly refresh monitoring groups work by tenancy, connection and capability,
  with separate attempt histories and logs.
- Analytical conversations provide structured summaries with evidence and
  answer inspection, and retain request status for interrupted connections.

### Documentation

- Updated installation and upgrade requirements for APEX 26.2.2.
- Added connected-tenancy and MCP administration guides; updated forecasting,
  navigation, security and assistant guidance.

Review [Upgrade](docs/upgrade.md) before applying this release. New connections,
forecast setup and MCP query access require explicit target configuration.

## 26.11.02.01 - Cost Intelligence

### Added

- **Analysis → Cost intelligence** with saved cost comparisons, future cost
  estimates for the rest of the month, three months and six months, and
  statistical reviews of unusual cost changes.
- Forecast charts combining recorded costs and future estimates, with daily
  and monthly views and a choice of calendar totals or 730-hour equivalents.
- Consumption scenarios for comparing an explicit percentage change with a
  saved forecast, plus saved-evidence downloads.
- Home summaries for future report cost and unusual cost changes, linked to
  the corresponding Analysis views.
- A read-only Cost Intelligence readiness report in the standalone installer.

### Modified

- In-app updates now separate release inspection, update preparation and
  confirmation of application changes, with progress, resume and prerequisite
  retry controls.
- Setup guidance includes examples for cost-report locations and tag keys.

### Documentation

- Added Cost Intelligence usage, prerequisites, configuration and operating guidance.
- Updated installation and upgrade instructions for the supplied installer and
  in-app update workflow.

Cost Intelligence requires target configuration and suitable history before
results are available. See [Cost Intelligence](docs/cost-intelligence.md).

## 26.10.22.03 - Cloud Advisor

### Added

- **OCI Tools → Cloud Advisor**, an information-only view of saved OCI
  recommendations, grouped by type with affected resources and recorded evidence.
- Workload and search filters, source estimates in their recorded currency,
  recommendation/resource CSV downloads, and links to authorized inventory
  and matched resource cost history.
- Daily **Cloud Advisor refresh** collection, enabled by an administrator.

### Documentation

- Added Cloud Advisor guidance covering recommendations, estimates, resource
  details, cost-history links and CSV downloads.
- Updated installation, configuration, access-control, administration, upgrade,
  FAQ and troubleshooting guides for Cloud Advisor.

See [Cloud Advisor](docs/usage.md#cloud-advisor) for usage and
[Administration](docs/administration.md#schedules-and-running-jobs) for collection setup.

## 26.10.18.06 - OCI Limits

### Added

- **OCI Tools → Limits & Usage** for administrators to review service limits,
  used and available quantities, utilization and collection status.
- Search and filters for service, scope, region, availability domain and usage,
  with details for each selected limit.
- Nightly limits collection with snapshot freshness and failure reporting.
  A failed rebuild preserves the previous snapshot and marks it stale.

After installation or UPDATE, review OCI access and enable the new **OCI Limits**
job when ready. Refreshing the page reads the saved snapshot; it does not start
collection or change OCI resources. See the [user guide](docs/usage.md#limits-and-usage).

### Documentation

- Consolidated infrastructure, requirements and INITIAL instructions into
  Install MetisCloud, and combined first sign-in, Setup and settings into
  Set up and configure MetisCloud. Verification steps are included where needed.
- Recommended Autonomous AI Lakehouse and added generic IAM and SQLcl examples,
  persistent recovery-journal guidance and restricted-user verification.
- Removed redundant guides and updated navigation.
- Explained INITIAL command options, defaults and prompts, including the
  distinction between guided input and parameterized installation.
- Clarified DBA ownership of schema backup and recovery, APEX reinstallation
  requirements and checks before returning to service.
- Added selected demo screenshots, linked the raw video for browser playback with
  a direct MP4 download, and documented issue reporting and contributions on both hosts.

## 26.10.18.02 - Initial public baseline

### Included

- MetisCloud application bundle for Oracle Autonomous Database with managed APEX.
- A self-contained installer for INITIAL and UPDATE, with guarded failed-install
  cleanup and uninstall modes.
- Archive validation that rejects links and special files before extraction,
  enforces size limits, and checks the extracted data.
- Cost and usage reporting, resource inventory, workload budgets, subscription
  credits and collected availability metrics.
- Optional AI assistance and in-app page help.
- Installation, Setup, access-control, administration, backup, recovery and
  troubleshooting guides, plus a product overview video.
- PolyForm Noncommercial 1.0.0 license and third-party notices.

### Deployment notes

UPDATE requires a target deployment manager that supports `mc-delta-2`.
An update can replace customized prompts, guardrails, semantic definitions and
page help. Review the [replacement and retention rules](docs/upgrade.md#what-update-replaces-and-preserves)
and take a recovery checkpoint before applying it.

### Known limitations

The legacy Table Helper shortcut has no standalone destination. Use
**Dataset Configuration → Source** for table metadata and
**Advanced Diagnostics → Native Schema Probe** for schema investigation.

Follow [Installation](docs/installation.md) and
[Set up and configure MetisCloud](docs/configuration.md) for your environment.
