# Cost Intelligence

Cost Intelligence adds saved cost comparisons, future report-cost estimates and
statistical reviews of unusual costs to Analysis. Home links to the matching
saved forecast and unusual-cost views. These features need configured scopes,
eligible history and a successful background refresh; installing the bundle
alone does not produce results.

## Choose a reporting scope

Open **Analysis → Cost intelligence** and select one billing account and currency,
with an optional exact named workload. In a parent/child organization installation,
**All active accounts** and one currency select **All organization tenancies**.
An individual account never receives the organization total. Your current access
still applies. Forecast is the default view; choose Changes or Anomalies for those tasks.

Advanced filters, individual resource selections, Cloud Advisor's resource-cost
context and combined workload scopes are not supported by these saved results.
An unavailable selection is not silently broadened to the whole account. Keep
using Overview, Daily Usage or Create Export for those reporting scopes.

Refresh reads published results. It does not load source reports, train models
or enable schedules. An unavailable amount is not zero cost. Read the saved
period, publication time, data cutoff and coverage notices before interpreting it.

## Compare historical costs

In **Changes**, **Latest saved comparison** selects the newest available saved
comparison for your exact scope, independently of Overview's dates. The recurring
producer compares the latest seven mature days with the preceding seven days.
Mature history ends four UTC days before the current day.

Read both periods in **Published comparison (UTC)**. Choose **Match page dates**
only for an exact saved match to the page's From/To dates. If none exists, use
**Use latest saved comparison**, or retain the unavailable result.

Compare the observed amount, comparison amount and signed difference. Daily
rates help when periods differ in length. The contribution table provides detail,
not a substitute total. **Details** shows quantities, effective rates and other
comparison evidence. Arithmetic differences do not prove their cause, and
contact tags do not establish verified ownership. Search and sorting apply only
to the current table page; use Previous/Next for other rows.

## Read a forecast

In **Forecast**, choose **Rest of month**, **3 months** or **6 months**. These are
saved estimates of future normalized report cost, not invoices or credit balances.
Rest of month begins tomorrow and ends on the current UTC month's final day.
On that final day, there are no remaining future days and the result is unavailable.

The daily chart distinguishes settled costs, recent estimates pending actuals,
and future predictions. Recent estimates are labelled and do not change the saved
future-period total, scenarios or exports. Missing observations or estimates remain
gaps, never zero. Monthly view offers
**730-hour equivalent** for rate comparison or **Calendar total** for saved calendar
amounts. A 730-hour equivalent scales the known amount by its represented hours;
it is not a recalculated bill. Partial months remain partial even after scaling.
Spend cards, future-period totals, daily predictions and scenarios retain their
calendar amounts.

Home's **Forecast cost → This month** is a whole-month outlook: settled actuals
plus saved estimates for the remaining dates. It is different from the strictly
future **Rest of month** period in Analysis. A missing required day makes the
whole-month projection unavailable. Home identifies an overnight result retained
from the previous day instead of presenting it as freshly calculated.

Expand **Model details and limitations** for the selected method, training dates
and diagnostics. Forecasts use up to 13 active calendar months of eligible
history. Retrospective error metrics are not confidence scores or guarantees of
future accuracy. Unknown provider coverage and missing history remain explicit;
the application does not invent uncertainty ranges or savings probabilities.

**Queue saved evidence export** requests the selected saved evidence. Treat the
download as operational data and store it privately.

## Investigate unusual costs

**Anomalies** shows saved findings for the authorized scope. The statistical review
assesses the latest seven mature UTC days against earlier eligible observations.
It is separate from qualified operational incidents. Statistical flags identify
patterns to investigate, not confirmed billing errors, outages or realized savings.

Read assessed-day coverage alongside the counts. Seven assessed days can support
a genuine zero count; insufficient or partial assessment shows N/A. Missing days
are never filled with zero. Home's unusual-cost summary links to the matching
saved review and dates. A revoked or changed scope can make an old link unavailable.

Statistical findings do not enable notification delivery. Any separately available
legacy incident evidence retains its own coverage and calibration requirements.

## Compare a consumption scenario

Expand **Consumption scenario**, select a saved forecast and future start/end
dates within its window, then enter a percentage from -100 to 1000. Select
**Calculate scenario** to record the scenario with your identity and assumptions.
This is an explicit write; simply reading or refreshing a forecast creates none.

The scenario is a deterministic percentage overlay. It does not change OCI
resources, alter the baseline forecast or establish a recommendation or saving.
Budget and credit-risk measures remain unavailable where their required period,
allocation or coverage evidence cannot be established.

## Prepare and operate Cost Intelligence

This section is for the DBA and application administrator. Native machine learning
runs inside the database; no Python runtime, notebook or external ML service is
required. The application owner needs `CREATE MINING MODEL` and
`EXECUTE ON SYS.DBMS_DATA_MINING`, together with the release's other prerequisites.
Do not grant mining privileges to individual APEX users or use broader ANY MINING
privileges. The DBA must review algorithm availability, quota, temporary space
and resource capacity on the actual target.

Run the installer's read-only report from a fresh direct application-owner
connection, outside APEX and without a proxy:

```bash
bash db/deployer/install_mc_bundle.sh \
  --mode OML_READINESS --connection MC_TARGET
```

It needs no bundle or ADMIN connection and does not grant privileges, capture
data, train models, publish results or enable jobs. Successful exit means the
report ran; inspect each section. Runtime and scheduled execution can remain
UNVERIFIED. NOT_CONFIGURED, BLOCKED and UNAVAILABLE require investigation.

Use the managed workflow rather than configuring model policies in SQL:

1. As an application administrator, open **Application Configuration → Forecasts
   and insights**, or select **Open forecast setup** on Home.
2. Select **Set up forecasts** and review the discovered targets. Standalone
   targets are account/currency pairs. Organization targets cover ingested
   organization tenancies in one currency; currencies are never added together.
3. Read the confirmation. Setup replaces covered account-level forecasting
   choices through managed background work. Workload-specific choices remain
   separate, and existing results stay available until replacements succeed.
4. Select **Enable recurring refresh after verified setup work succeeds** only
   when you approve recurring work. Leaving it unchecked preserves existing
   schedule choices; it does not necessarily turn an existing schedule off.
5. Follow **Accounts and currencies** and **Results and background activity**.
   Leaving the page does not stop saved work. Use **Check status** on return.

**Currency awaiting data** or **Waiting for data** means usable input is missing;
it is not a zero forecast. **Partially completed** preserves successful targets.
Use **Retry unfinished setup** for eligible remaining work. After completion,
**Refresh forecasts** explicitly starts fresh background work. Ordinary report
Refresh still reads saved results only. If a submission response is uncertain,
use **Check saved request** before submitting another operation.

Managed forecasts select methods for each currency and horizon, using the
available historical comparisons. A daily-average fallback may be appropriate
when comparable history is thin or a trend offers little improvement. Read the
selected method and limitations; managed selection does not guarantee accuracy.

**Pause recurring refresh** stops future managed refreshes. Already queued work
and independent workload schedules can continue. Approved organization refreshes
rediscover same-organization members and currencies; each currency still needs
usable data and verified work. Check effective scope activation as well as job
state: a running shared Scheduler job alone does not activate account forecasts.
Use this workspace for forecasting activation, not generic Scheduler controls.

Verify saved results with both privileged and restricted users. Installation,
UPDATE and the read-only report do not start forecast setup or enable new
recurring forecasting. Statistical reviews and notification delivery retain
their separate evidence and activation requirements.

Use [Administration](administration.md#schedules-and-running-jobs) for schedule
controls and [Troubleshooting](troubleshooting.md#cost-intelligence-is-unavailable)
for missing results. Retain diagnostic and model-cleanup evidence privately;
never remove unrelated database models to make a refresh pass.
