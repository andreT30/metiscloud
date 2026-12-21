# Connected OCI tenancies and billing feeds

MetisCloud's original Resource Principal connection remains the starting point.
Administrators can also register independently authenticated OC1 commercial and
OC19 sovereign tenancies. Inventory connections and billing feeds are separate:
one billing feed can cover charges for more than one tenancy.

Complete ordinary [Setup](configuration.md) first. Have the remote OCI owner
approve the user, API signing key, read permissions and intended collection scope.
Database networking and OCI IAM are separate prerequisites. These screens do not
create remote IAM policies or register the public key for you.

## Prepare a signing credential

Open **Administration → Application Configuration → Credentials Management**.

1. Register the public half of the API signing key with the approved OCI user.
2. Select **Create credential**. Use a name beginning with a letter, followed
   only by letters, numbers or underscores, such as `REMOTE_REPORTING`.
3. Enter the remote tenancy/user identifiers and public-key fingerprint. In the
   dedicated key field, enter the Base64 body of the matching unencrypted private
   key without its PEM header/footer. The browser encrypts it before submission
   and clears the field when submitted or closed. Continue to require HTTPS and
   protect the original key; this is not permission to share it in logs or issues.
4. Save and confirm that the new credential appears in the list.

If a DBA already created the signing credential with `DBMS_CLOUD` in the
application schema, select **Register existing credential** instead. This records
its database name and tenancy identifier without requesting the key again.
Registered database credentials remain under DBA ownership.

Do not paste signing keys into application settings, ordinary assistant prompts,
email configuration, screenshots or a repository file.

## Add and test the connection

Open **OCI connections → Add connection**. Enter the display name, tenancy
identifier, realm, actual home region and intended collection regions. Include
the home region and select the registered credential. Creating this connection
does not replace the default Resource Principal settings.

Choose **All collectors**, **All resource topology**, or individual capabilities.
The form adds required dependencies. Save, select the connection row and choose
**Test connection**. Read **Connection details** for each capability and region;
a successful compartment test alone does not establish access to every service.

For OC19 signing connections, use **ADB network ACL → Copy SQL** and have the DBA
review and run that block on the hosting Autonomous Database before testing.
It covers the required OCI and exact Object Storage hosts for that connection.
Do not replace it with unrestricted outbound access or disable TLS validation.

Enable collection only after the current configuration's required tests pass.
With the broad collector presets, independent capabilities can proceed while
other failures remain visible. Explicitly selected capabilities must meet their
own admission checks. Editing the configuration invalidates old test evidence.

If a test fails, inspect the operation, resolved host, HTTP status, OCI request
reference and Oracle error. No HTTP status means there was no recorded OCI
response status for that probe. Check realm, home region, credential tenancy,
IAM and database network access before repeating the test.

## Configure a FOCUS report source

Open **FOCUS report sources → Add report source**. This configures billing data,
not an additional inventory connection.

1. Select the billing connection, approved Object Storage location and prefix.
2. Declare the billing account, subscription, currency, reporting period and
   covered tenancies. Subscription-level charges without tenancy attribution
   need one authoritative source; overlapping feeds must not duplicate charges.
3. Save, select the source row and run **Test listing**.
4. Run **Read approved report** with the approved object name. Listing permission
   alone does not prove that the contents can be read.
5. Choose **Refresh billing subscriptions** and **Validate coverage**. Resolve
   overlap or incomplete shared-subscription coverage before **Enable feed**.

Choose the changed-object policy explicitly. The default stops changed reports
for review; the atomic replacement option supersedes the earlier version.
Replaying the same successfully processed object does not add its charges again.
Each feed retains its own files and attempts, so investigating one failure does
not require resetting another feed's history.

## Monitor, rotate or disable

In **Scheduler Jobs → Nightly refresh**, inspect the recorded steps for the root
tenancy, children and external connections. Collection runs in ordered phases,
with independent outcomes and retries. A failed topology family retains its last
published snapshot; dependent steps wait for prerequisites. A successful feed
does not prove complete inventory, and inventory success does not prove billing
coverage.

To rotate an in-use credential, register the new public key in OCI, select the
existing credential and choose **Rotate**. Save the candidate under a new name,
select it and use **Test and activate rotation**. Keep the old public key until
the switch succeeds and review remote revocation separately.

**Disable collection** stops future collection for that connection. A disabled
connection can be deleted only when its references permit it; report sources or
collection history can block deletion. **Remove credential** applies only to
unused credentials created through this workspace. Have the DBA manage credentials
registered from the database. Disabling collection does not erase retained data
or automatically revoke the remote OCI key.

Use the page's **?** help for the current capability requirements. Keep connection
identifiers, private keys, raw responses and diagnostic records out of public
issues. See [Security](security.md) and [Administration](administration.md).
