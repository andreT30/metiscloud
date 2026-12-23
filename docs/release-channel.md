# Stable update announcements

This guide is for release maintainers. The prepared-update preview reads
`updates/stable.json` from GitHub's `main` branch. Publishing an announcement
advertises a reviewed ZIP; it does not install it or enable discovery on a target.
See [Upgrade](upgrade.md) for target configuration and administrator approval.
Manual installation continues to use `bundle-app.zip` and the standalone installer.

## Release metadata and retention

Public release titles contain only the product and version. Release descriptions
link to the [changelog](../CHANGELOG.md). The changelog lists brief feature
highlights and general bug fixes.

Keep the two newest published releases and their associated tags. Remove older
releases only after the new ZIP and signed announcement have been verified.
Never delete the release referenced by the active channel. Tag removal does not
rewrite commit history. Older release downloads are not retained, so keep any
required recovery artifacts privately before upgrading.

## Review the asset before signing

Publish the reviewed ZIP as `metiscloud-VERSION.zip`, with its checksum and the
matching standalone installer. Confirm the downloaded ZIP's byte size and SHA-256
against the approved bundle. Record its actual numeric GitHub ZIP asset ID;
release IDs, tag names and automatically generated source archives are not ZIP
asset IDs. Never replace an existing release ZIP with different bytes.

Pin the signing inputs to repository `andret30/metiscloud` and channel `stable`.
The channel sequence is independent of the application version. Use the next
unused positive sequence; keep it unchanged when retrying the same announcement.
Do not reset it when an announcement is withdrawn. The approved minimum starting
version is an inclusive eligibility floor, not a substitute for updater protocol
or platform compatibility checks.

## Sign and publish last

Use the approved maintainer utility, `github_channel_manifest.py`, supplied
separately. Keep the private key outside the checkout. The public verification
key must come from the established trust record. Set the following variables
privately from the approved release record before running:

```bash
python3 "$CHANNEL_TOOL" sign \
  --repository andret30/metiscloud --channel stable \
  --bundle "$RELEASE_ZIP" --asset-id "$RELEASE_ASSET_ID" \
  --sequence "$CHANNEL_SEQUENCE" --minimum-version "$CHANNEL_MINIMUM_VERSION" \
  --private-key "$CHANNEL_PRIVATE_KEY" --output "$CHANNEL_CANDIDATE"

python3 "$CHANNEL_TOOL" verify \
  --repository andret30/metiscloud --channel stable \
  --bundle "$RELEASE_ZIP" --manifest "$CHANNEL_CANDIDATE" \
  --public-key "$CHANNEL_PUBLIC_KEY"
```

Compare the verified payload with the approved version, sequence, minimum version,
asset ID, ZIP size and digest. The utility refuses to overwrite an existing output;
use a fresh private staging directory for a new attempt. Do not edit signed bytes.
The announcement uses the `metiscloud-channel-1` envelope with `payload` and
`signature`, verified using the trusted public key.

Only after asset and signature verification, copy the candidate to
`updates/stable.json`, commit that file alone, and push `main` to GitHub and
GitLab without force. Verify that both remotes have the announcement commit.
Download the public announcement, compare its bytes with the candidate and verify
its signature and ZIP again. Use the canonical explicit branch URL:

```text
https://raw.githubusercontent.com/andreT30/metiscloud/refs/heads/main/updates/stable.json
```

Branch URLs can briefly serve a cached earlier announcement. Retry a fresh read;
never accept different bytes or an invalid signature merely because a push
succeeded. Persistent disagreement requires investigation. Retain the publication
and verification records privately. Then apply the two-release retention policy.

Never publish key material, unsigned placeholders or signing configuration.
Deleting an announcement does not roll back an installed update. Recovery follows
[Backup and recovery](backup-and-recovery.md).
