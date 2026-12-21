# Shared MCP access and administration

The optional shared MCP gateway lets approved clients ask questions of published
MetisCloud analytical datasets. It shares the configured bot models and semantic
definitions. Installation does not create an OCI MCP server, configure identity
bindings, approve datasets or enable queries.

MCP access is a separate boundary from APEX sign-in. A database role or a successful
client connection alone does not grant data access. This release requires verified
OCI IAM identities linked to active MetisCloud SSO Administrators or Contributors
with full workload visibility. Do not use this route to expose restricted-User
workloads or share an administrator's identity with other people.

## Prepare the target

The database, identity and OCI Database Tools administrators must prepare:

- An IAM-mapped database login dedicated to the gateway, with `CREATE SESSION`
  and execution access to the application owner's `MCP_API_PKG`. Do not grant
  generic SQL execution tools, table access or administration packages to clients.
- A Database Tools connection using token-based authentication and authenticated
  principal identity, and an MCP server with the intended identity domain and
  reachable database endpoint. Private databases need the appropriate private route.
- The exact `MCP_User` application role for the intended IAM group, scoped OCI
  invocation/connection permissions, and a registered OAuth client for the chosen
  MCP client. Keep real identifiers and callback settings in private configuration.
- Published semantic datasets, shared bot/provider configuration and the correct
  `BOT_ENVIRONMENT` for this target.

Register only the four gateway tools below. They call the application owner's
package, not arbitrary client SQL. Replace `APP_OWNER` with the installed parsing
schema. Tool variables must match the package arguments.

| Tool | SQL expression | Variables |
| --- | --- | --- |
| `metiscloud_bot_authorization_v2` | `APP_OWNER.MCP_API_PKG.AUTHORIZATION()` | None. |
| `metiscloud_list_datasets_v2` | `APP_OWNER.MCP_API_PKG.LIST_DATASETS()` | None. |
| `metiscloud_query_data_v2` | `APP_OWNER.MCP_API_PKG.QUERY(:question, :dataset, :conversation_id, :request_id)` | Question and exact dataset; optional conversation handle and client-retained request ID. |
| `metiscloud_request_status_v2` | `APP_OWNER.MCP_API_PKG.REQUEST_STATUS(:request_id)` | The original request ID. |

Each expression is used in a `SELECT … AS result FROM dual` custom SQL tool.
Use synchronous tool transport; queued data questions are followed through the
gateway's status tool. Registering a tool does not authorize its caller.

## Link identities and approve datasets

The application owner must verify and record each user's OCI identity, domain
and server against that same person's MetisCloud SSO principal, realm and provider
subject. Do not infer this link from a display name or email address.

Initial bindings use the target's reviewed `MCP_SCOPE_BINDINGS_JSON` configuration:
contract `mcp.access.v2`, a complete `principals` list, and a `datasets` list for
the exact environment and published definition hash. The owner can inspect that
hash through `MCP_METADATA_PKG.CAPTURE`. Keep the reviewed configuration private.
Replacing the complete list can revoke omitted entries; do not overwrite existing
bindings with a one-user example.

An initial dataset approval is separate from semantic publication. Later semantic
or column-index changes can invalidate an MCP approval. Open **Administration →
Administration tools → MCP Settings → Dataset approvals**, choose **Reapprove
dataset** and confirm only after reviewing the new definition. Reapproval exposes
the current approved version to existing eligible linked users.

## Enable queries deliberately

1. In **MCP Settings**, inspect the dataset's effective shared configuration.
   Change inherited model settings in **Bot Configuration**, not by creating a
   second MCP-only provider configuration.
2. Set or edit **Access, budgets and retention policy**. Match the database login,
   identity domain and MCP server exactly. Keep queries disabled during setup;
   authorization and dataset listing can be tested separately.
3. Review provider-call limits, request deadline and evidence/result retention.
   Save a new revision. For a revision conflict or uncertain save, inspect the
   active revision before retrying. Do not assume a deadline terminates an already
   executing Oracle statement.
4. Connect an approved MCP client using each person's own OCI sign-in. Verify an
   authorized response and the exact case-sensitive dataset list.
5. Have the application owner approve and enable the installed MCP worker, then
   enable queries in the policy. Verify both query enablement and execution
   readiness before submitting a small question with a known answer.
6. Confirm the result and its request evidence in **MCP Status**. Also verify denial
   for an unlinked, disabled or unapproved identity/dataset before wider use.

For the global policy's first revision, use this generic structure in **Content**.
Replace every angle-bracket placeholder privately and keep queries disabled
until the preceding checks pass:

```json
{
  "contract": "mcp.policy.v1",
  "enabled": true,
  "query_enabled": false,
  "database_user": "<IAM_MAPPED_DATABASE_LOGIN>",
  "domain_ocid": "<IDENTITY_DOMAIN_OCID>",
  "server_ocid": "<MCP_SERVER_OCID>",
  "max_provider_calls": 12,
  "request_timeout_seconds": 600,
  "summary_retention_days": 30,
  "payload_retention_days": 1,
  "result_retention_hours": 4,
  "capture_raw": false,
  "provider_timeout_seconds": 120,
  "max_input_bytes": 262144,
  "max_response_bytes": 262144
}
```

These are example limits, not required capacity settings. Review them against
your cost, retention and service policies. Keep the provider timeout within the
request deadline. **Save new revision** records the policy; do not overwrite an
existing revision without reviewing its active values.

The client should retain a fresh 32-character uppercase hexadecimal request ID
before submission. If a response is lost, check that
request through the status tool rather than resubmitting the question. A repeated
question can execute again and incur model costs. Reuse a conversation handle
only for the same signed-in user's intended conversation.

## Inspect requests and usage

**MCP Status** separates queries, invocations and other operations. Filter by time,
dataset, operation and outcome. **Find request by reference** can locate retained
requests outside the current table filters. Inspect stages, SQL attempts and
provider calls; transport acceptance is not the same as a successful data query.

Read usage/pricing coverage alongside cost estimates. Unknown counters are not
zero, partial pricing is a subtotal, and currencies are not converted or combined.
Estimated model costs are not a provider bill or a measure of client-side costs.

The LLM call inspector can expose questions, approved schema context and generated
SQL. Treat it as sensitive administrator evidence. LLM diagnostic capture is
separate from the legacy `capture_raw` policy flag; setting that flag false does
not turn these diagnostic records off. Expired evidence is unavailable and does
not authorize replaying a query to recreate it.

**MCP_User** grants no access to the application's MCP Settings or MCP Status
screens. Disable query access before investigating unexpected exposure. Local
principal disablement or removal of its verified link revokes that user's gateway
access. Review OCI role and token/session revocation separately with the identity
administrator. See [Access control](access-control.md) and [Security](security.md).
