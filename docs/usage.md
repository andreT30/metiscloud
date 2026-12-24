# Use MetisCloud

After an administrator completes [Setup](configuration.md#complete-setup) and
assigns your access, start with a reporting period covered by a successful load.

For a high-level directory and the **?** help button or page-help widget, start
with [Pages and in-app help](pages-and-help.md).

Start with a question and a completed reporting period. Confirm currency,
billing account, workload and data freshness before comparing numbers.
MetisCloud supports operational FinOps analysis; confirm important financial
conclusions against provider reports and your accounting controls.

| What you want to do | Open |
| --- | --- |
| Review credits, forecasts and spend concentration | Home |
| Explain a cost change or compare consumption | Analysis |
| Inspect resources, compartments and relationships | OCI Tools |
| Repeat a saved cost view | My Reports |
| Review collected availability evidence | Availability Metrics |
| Ask about approved data or reference material | MetisCloud Chat / Metis Bot |
| Find completed files and budget alerts | Notification bell / My Notifications |

Pages and data depend on your role, individual workload assignments and enabled
features. If you see Awaiting workload assignment, ask the administrator to
activate your assignments. Do not use another person's account.

## Home: credits and workload spend

Select currency and billing account first. The projection date affects forecasts,
not historical reporting periods. Read the 7-day and 30-day consumption-rate
forecasts separately; they can differ after a recent cost change. Remaining
credits and estimated depletion are forecasts, not an invoice.

The subscription cards and completed-month charts show the broader position.
**Largest workload shares** ranks the top five workloads across six completed
calendar months and groups the rest as **Other workloads**. **Workload cost
trend** defaults to 15 workloads, with the remaining workloads grouped as Other.
It shows six completed months plus the current month to date when data is
available. The MTD point contains actual costs through two calendar days before
today; it is a partial period, not a workload forecast. Rankings and share
percentages use completed months.

Select a workload to inspect its monthly or recent weekly pattern. The workload
explorer starts with the last 30 days; completed months and rolling periods have
different boundaries. Recent reporting stops two days before today.

CSV, PNG and PDF actions apply to their selected view. The extended Excel
comparison includes totals and detail for its comparison frames; check those
periods before comparing it with an on-screen chart.

Subscriptions appear in a carousel. Use its arrows, swipe, or the arrow keys
while it has focus; **Show all** displays a vertical list. Forecast cost defaults
to the whole current month, combining settled costs with labelled estimates.
This is separate from the credit projection date and Analysis's future-only
Rest of month period.

![Home dashboard using approved demo data](media/home-demo.png)

A failed or unavailable component is not a zero value. Reset filters and retry
once, then ask the administrator to inspect ingestion if the problem persists.

Home also shows saved future report-cost and unusual-cost summaries when
configured. Select a summary to open its matching Cost Intelligence view in
Analysis. These summaries are separate from credit balances and do not start
model training when refreshed. See [Cost Intelligence](cost-intelligence.md).

## Daily Cost: compartment filtering

Use the compartment filter in **Daily Cost** to focus the report on the relevant
compartments. Check the selected compartment scope when comparing results or
investigating an unexpected total, and clear the filter to return to the broader
view permitted by your access. A filter does not grant access to additional data.
For detailed control behaviour, open the page's **?** help or Page Help Assistant.

## Analysis: investigate a change

![Analysis cost chart and pivot using approved demo data](media/analysis-cost-demo.jpg)

1. Select currency, billing account, workload, daily/weekly/monthly granularity
   and the period. The latest selectable date is two days before today.
2. Add Advanced Filters only as needed: environment, region, tenancy, service,
   charge or resource. Resource search returns a bounded list; refine the text
   if the resource is not among the first 100 results.
3. Use Overview to locate movement. Review category and compartment detail
   with the full compartment path so similarly named compartments stay distinct.
4. Use Columns where offered to stage Charge Description or SKU, then Apply.
   Cancel retains the current selection.
5. Open **Cost intelligence** for saved forecasts, cost comparisons and unusual
   cost findings. Select one account, currency and, optionally, an exact named
   workload. These results have their own saved reporting periods and availability
   requirements; see [Cost Intelligence](cost-intelligence.md).

Budget cards need one selected workload and a budget in the same currency.
An environment filter makes the workload-wide comparison unavailable.
The 730-hour budget projection uses the 30-day cost rate ending at the selected
period end. It is separate from the saved Cost Intelligence forecast. Missing budget or
comparison data does not mean zero.

### Compare usage quantities

![Daily usage grouped by service, SKU and unit using approved demo data](media/analysis-daily-usage-demo.jpg)

Open Daily Usage with the intended scope. Read category, charge description, SKU
and unit together. Do not add CPU time, storage and requests into one quantity.
A missing comparison is different from zero usage.

Excel downloads the filtered report. PivotTable produces a workbook with
rearrangeable fields and an included Source Data sheet. Refreshing that workbook
uses its included data, not the live application. Keep mixed-unit grand totals
off unless the chosen fields make them meaningful.

### Download a report file

Use **Create Export → Scope → Shape → Review** for a background CSV/JSON file.
Include Usage Unit with Usage Quantity and Pricing Unit with Pricing Quantity.
Submit once, then follow My Exports or the notification bell.

Completed files remain available for seven days. Download to approved storage
if needed longer. An email link requires sign-in. A failed request is not a
usable partial result. Only terminal requests can be deleted; deletion removes
the stored file and linked notification permanently. Queued/running work is
protected from that deletion.

## OCI Tools: inventory and relationships

In OCI Inventory, stage filters, Apply, then select a resource for its identity,
placement, governance and tags. A compartment selection matches that compartment
exactly; it does not automatically include descendants. Path text searches and
hierarchy selections can represent different scopes.

CSV/JSON downloads cover the filtered inventory through bounded batches.
They contain operational identifiers and metadata, so store them privately.

Use **Save view** in Inventory to keep the current filters and columns in this
browser. Applying or deleting a view changes the preset, not resources or access.
Daily usage remains separated by billing unit; unlike units cannot be added.

Analytics opens with **Overview & Cost**. Group estate resources by type, region
or compartment and choose how many ranked groups to show. Select a billing
currency for the latest complete 30-day service-cost comparison; **View service
figures** provides the amounts behind the chart. Currency amounts stay separate.

Switch to **Topology** for direct OCI relationships. **All compartments** diagrams
show the authorized hierarchy; other diagrams support compartment and resource
selection. Expand or collapse branches and inspect **Topology results** for the
returned relationship rows. Inventory and Analytics filters are independent.
Read collection coverage before treating a missing relationship as proof that
resources are unrelated. Topology does not change OCI resources.

Policies and Compartments show searchable hierarchy and details. **Load Policies**
starts ingestion and requires administrator permission. It is not a display
refresh. Ask an administrator to investigate missing collection before starting
another load.

### Limits and usage

Administrators can open **OCI Tools → Limits & Usage** to review the configured
tenancy's service limits, used and available quantities, utilization and latest
completed refresh date. Search by service, description or limit identifier, then
filter by service, scope, region, availability domain, utilization or collection
status. Global limits remain visible when a region or availability domain is selected.

Select a row and expand **Selected limit details** for its returned metadata.
OCI does not supply usage or available quantities for every limit; a dash means
the value is unavailable. Complete all-zero values show N/A and do not indicate
exhaustion. Read the status text alongside the utilization indicator, including
stale, failed or unassessable results. The **?** help explains each status.

Collection runs nightly and rebuilds the snapshot. A failed rebuild preserves
the previous snapshot and marks it stale; a snapshot older than 48 hours is also
stale. **Refresh** reloads saved data without starting collection or changing
OCI resources. Ask an administrator to inspect the **OCI Limits** job in
**App Config → Scheduler** if data is stale or collection failed.

### Cloud Advisor

Open **OCI Tools → Cloud Advisor** to review saved OCI recommendations. Select a
recommendation type to see its affected resources, then select a resource name
to open its details. The view is information-only: it does not apply changes,
assign work or record acceptance, dismissal or implementation decisions.

Search by recommendation type, resource name or identifier. In **Filters**,
choose a permitted workload or include zero resource estimates, then **Apply
filters**. Zero estimates are hidden by default; missing estimates remain
visible. Close or Escape discards unapplied filter changes.

Read estimates in their recorded currency. **OCI tenancy monthly estimate** is
OCI's separate recommendation-level value, not the sum of the displayed
resource estimates. It is available only to Administrators without workload or
search filters. Contributors see supported recommendations matched to inventory;
Users see only resources within their current workload access. Restricted views
do not expose tenancy-wide estimates or counts.

A missing estimate means OCI did not supply it. A recorded `-1` is shown as
supplied; do not interpret it as a saving. One resource may have several
recommendations, so adding estimates can double-count opportunities. Neither
an estimate nor a recommendation's disappearance proves realized savings.

Resource details show recorded OCPU and shape comparisons when supplied.
**Recorded OCI response** loads saved evidence when expanded. **View resource**
opens the authorized inventory view. **View cost history** opens Analysis only
when a billing match can be established. Analysis retains the matched account,
currency, region, service and resource; supported bucket matches also preserve
compartment and creation-date boundaries. Missing or ambiguous matches show a
message instead of opening a broader report. Changing or clearing the selected
resource ends that Advisor context. Background Analysis file creation is not
available for compartment-scoped bucket matches.

**Export CSV** downloads the selected type's resources, or the recommendation
summary when no type is selected. Resource results and downloads are limited to
500 matching rows; narrow the search if the limit is reported. Summary counts
are calculated before that limit. Files and raw evidence may contain resource
identifiers and operational details; keep them in approved private storage.

**Refresh saved recommendations** reloads the last complete collection without
calling OCI. Failed collections retain that snapshot. If a new collection
finishes while you are browsing, refresh before continuing. For missing or old
data, ask an administrator to review the
[Cloud Advisor refresh job](administration.md#schedules-and-running-jobs).

## My Reports: repeat a view

Select a saved report, period, dates and granularity, then Apply. The chart,
summary and detail use that reporting boundary. New report/Add workload, where
authorized, combines compartment, configured-tag or saved-workload scope within
your current access.

Give reports a recognizable purpose and recheck definitions after workload or
tag changes. Table search narrows loaded rows without rerunning the report.
A report workload does not change OCI resources or grant access to other data.

## Availability Metrics: interpret the evidence

![Availability metric cards and timelines using approved demo data](media/availability-metrics-demo.png)

Choose region, workload, namespace and a 7-, 30-, 60-day or custom window.
Custom windows are limited to 89 days and 20,000 intervals.

The headline is duration-weighted across complete intervals ending at least two
days ago. Missing metrics count as zero availability in that calculation;
the latest two days are excluded. Red intervals indicate absent-metric evidence
and amber intervals indicate recent collection progress.

This view does not prove an underlying resource outage or application
reachability. Distinguish measured availability, telemetry coverage and the
headline calculation. Stale or failed inventory also limits interpretation.
Use PNG/PDF for the selected charts and retain the scope/coverage explanation
when sharing them.

## Chat and page help

![Metis Bot using approved demo data](media/metis-bot-demo.png)

Select the intended approved dataset for data questions. Ask one question with
a period and grouping, such as "Show cost by service for the last complete
month." Answer clarification questions, then inspect the scope, explanation,
table and chart. Verify important totals in Analysis. A suggested question is
not proof that its data has been loaded.

Generic assistant file search depends on the reference files approved by your
administrator. Check any cited material before relying on the answer. Do not
enter secrets or information prohibited by your organization's AI policy.

Use follow-ups for the same topic and start a new conversation when changing
subjects. Report incorrect answers with a sanitized request/run reference.
The administrator can inspect Bot Logs; do not put raw prompts/results in a
public issue.

The page-help widget explains the current page. Its conversation is kept in
browser memory and disappears on refresh or navigation. Record a displayed
support reference such as WID-123 before leaving. It does not grant
administrative access or certify results.

## Notifications

My Notifications shows your own recipient records. Opening a notification marks
it read; Mark all read handles the displayed notification workflow without
resolving the underlying condition. Unread and active-budget states can overlap.

The bell shows one combined count: active budget alerts (even if read) plus unread
non-budget notifications, with each notification counted once. Amber means only
budget alerts are counted; red means at least one unread non-budget notification
is also present. The history table has its own count, so it need not match the bell.

An active budget alert cannot be deleted until its condition clears. Reading it
does not clear the budget condition. Deleting an eligible notification is
permanent. The list is bounded to 500 entries and prioritizes active budgets;
a table count is not an unlimited audit history.

## Empty results and errors

Check period, currency and workload first, then clear unnecessary filters.
Ask the administrator to compare the latest successful load with source report
availability. Inventory and billing use different sources, so an existing
resource need not yet have cost in the chosen period.

A page error is different from a valid empty result. Do not repeatedly queue
jobs to fix a display problem. Follow [Troubleshooting](troubleshooting.md).

The [five-minute product tour](media/README.md#watch-or-download) uses approved
demo data. It was recorded in September 2026; current labels and workflows take
precedence over the recording.
