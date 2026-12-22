# Publish a stable update announcement

This guide is for release maintainers. The prepared-update preview reads
`updates/stable.json` from the GitHub repository's `main` branch. Publishing this
file advertises an already published ZIP; it does not install that ZIP.

Target polling, background preparation and administrator approval are included
as a preview in 26.12.22.03. Complete target configuration and verification
before enabling discovery; see the
[preview guidance](upgrade.md#prepared-update-preview). Continue to use the
[manual upgrade guide](upgrade.md). Keep the root `bundle-app.zip`, its checksum
and the standalone installer available for manual installations and updates.

## Confirm the release and signing inputs

The announcement must bind to repository `andret30/metiscloud` and channel
`stable`. Use this lowercase repository value when signing and verifying. The
publication host is GitHub; pushing `main` to GitLab does not create a separate
GitLab update channel.

The worked example below records the first published channel release. For each
new release, substitute its verified version, actual ZIP asset ID, byte size and
digest throughout; never reuse an old asset identity. The example asset is:

| Field | Value |
| --- | --- |
| Release tag | `v26.12.21.04` |
| Application version | `26.12.21.04` |
| ZIP asset name | `metiscloud-26.12.21.04.zip` |
| Numeric ZIP asset ID | `915756062` |
| ZIP size | `8972897` bytes |
| ZIP SHA-256 | `b5b9fad2562e655e351781d3623aa04645ff93f1df7cbda0df86ee7f5889222b` |

The asset ID identifies the uploaded ZIP, not the release, tag or automatically
generated source archive. Preserve the published asset and tag. A different ZIP
requires a new reviewed release asset and a new announcement sequence.

Before signing, the owner must supply or confirm:

- The approved inclusive minimum starting application version, supported updater
  protocol and upgrade/bridge compatibility. Do not infer the minimum from the
  incoming version or from a successful manual installation.
- The next unused positive sequence from the channel's trusted publication record.
  It must exceed every previously announced sequence, including announcements
  later withdrawn. It advances independently of the APEX application version;
  database-only releases can advance it too. Do not reset it when a file is absent.
- An externally managed RSA signing key and the independently distributed public
  key that targets will trust. Never commit private keys, credentials or signing
  configuration. Arrange target public-key provisioning before channel activation.
- The approved maintainer signing utility, `github_channel_manifest.py`, supplied
  separately from this public distribution. It requires Python 3.11+ and OpenSSL.
  This guide does not require publishing the utility or any development source.

Until these inputs are confirmed, leave `updates/stable.json` absent. Do not
publish an unsigned example, empty file or placeholder at that path.

## Verify the existing GitHub asset

Run from a clean public checkout on `main`, using authenticated GitHub CLI for
maintainer operations. The following commands only download and inspect files:

```bash
mkdir -p .review
CHANNEL_WORK="$(mktemp -d .review/channel-26.12.21.04.XXXXXX)"

gh api repos/andret30/metiscloud/releases/assets/915756062 \
  --jq '{id, name, size, digest, browser_download_url}'

gh release download v26.12.21.04 --repo andret30/metiscloud \
  --pattern metiscloud-26.12.21.04.zip --dir "$CHANNEL_WORK"

printf '%s  %s\n' \
  b5b9fad2562e655e351781d3623aa04645ff93f1df7cbda0df86ee7f5889222b \
  metiscloud-26.12.21.04.zip > "$CHANNEL_WORK/expected.sha256"
(cd "$CHANNEL_WORK" && shasum -a 256 -c expected.sha256)
wc -c < "$CHANNEL_WORK/metiscloud-26.12.21.04.zip"
git show v26.12.21.04:bundle-app.zip > "$CHANNEL_WORK/repository-bundle.zip"
cmp "$CHANNEL_WORK/repository-bundle.zip" "$CHANNEL_WORK/metiscloud-26.12.21.04.zip"
```

Confirm the API response has the ID, filename and size above, and that the checksum
and byte comparison succeed. If GitHub returns a digest, it must match too. Stop
on any difference. On systems without `shasum`, use `sha256sum -c expected.sha256`
in the download directory. This identity check supplements the release's bundle
validation and publication review; it does not replace either.

## Sign and verify locally

Set these environment variables privately before running the commands below:
`CHANNEL_TOOL` (path to the approved utility), `CHANNEL_PRIVATE_KEY`,
`CHANNEL_PUBLIC_KEY`, `CHANNEL_MINIMUM_VERSION` and `CHANNEL_SEQUENCE`. Key paths
must refer to files outside the checkout. No default sequence or minimum is given.
Retain `CHANNEL_WORK` from the previous step in the same shell.

```bash
: "${CHANNEL_TOOL:?Set the approved signing utility path}"
: "${CHANNEL_PRIVATE_KEY:?Set the external private key path}"
: "${CHANNEL_PUBLIC_KEY:?Set the trusted public key path}"
: "${CHANNEL_MINIMUM_VERSION:?Confirm the minimum supported starting version}"
: "${CHANNEL_SEQUENCE:?Confirm the next unused channel sequence}"

python3 "$CHANNEL_TOOL" sign \
  --repository andret30/metiscloud --channel stable \
  --bundle "$CHANNEL_WORK/metiscloud-26.12.21.04.zip" \
  --asset-id 915756062 --sequence "$CHANNEL_SEQUENCE" \
  --minimum-version "$CHANNEL_MINIMUM_VERSION" \
  --private-key "$CHANNEL_PRIVATE_KEY" \
  --output "$CHANNEL_WORK/stable.json"

python3 "$CHANNEL_TOOL" verify \
  --repository andret30/metiscloud --channel stable \
  --bundle "$CHANNEL_WORK/metiscloud-26.12.21.04.zip" \
  --manifest "$CHANNEL_WORK/stable.json" \
  --public-key "$CHANNEL_PUBLIC_KEY" > "$CHANNEL_WORK/verified-payload.json"
cat "$CHANNEL_WORK/verified-payload.json"
```

The tool derives bundle identity, lineage and updater requirements from the ZIP.
It does not upload files, deploy an update or prove that the chosen starting
baseline is supported. Review its verified output against the approved release:
asset ID `915756062`, size `8972897`, the exact digest and version above, plus the
approved minimum and sequence. Repository/channel binding, signature and supplied
ZIP metadata must all verify. The public key must come from the established trust
record, rather than being accepted because it accompanies this announcement.

The `metiscloud-channel-1` JSON envelope has exactly `payload` and `signature`.
The payload contains canonical JSON encoded as base64; the signature covers those
exact bytes using RSA PKCS#1 v1.5 with SHA-256. Do not hand-edit or re-encode a
signed announcement. The utility refuses to overwrite its output: use a fresh
local candidate directory if a signing attempt needs to be repeated.

## Publish the announcement last

Complete release-asset review and signing verification before changing the stable
path. Require a clean `main` checkout and reconcile both remotes first. Review
any existing announcement and the trusted sequence record before replacing it.
Only the already verified candidate belongs in this commit:

```bash
mkdir -p updates
cp "$CHANNEL_WORK/stable.json" updates/stable.json
git diff --check
git add -- updates/stable.json
git diff --cached -- updates/stable.json
git commit -m "release: announce 26.12.21.04 on stable"
git push origin main
git push gitlab main
```

Inspect the complete staged file inventory before committing; it must contain no
keys, local verification output or unrelated changes. Never force-push to bypass
a rejected update. A GitLab push failure does not undo the GitHub announcement.

Retrieve the public announcement and verify it again against the trusted key and
the exact release ZIP:

```bash
curl --fail --location --proto '=https' --proto-redir '=https' \
  https://raw.githubusercontent.com/andret30/metiscloud/main/updates/stable.json \
  --output "$CHANNEL_WORK/published-stable.json"
cmp "$CHANNEL_WORK/stable.json" "$CHANNEL_WORK/published-stable.json"
python3 "$CHANNEL_TOOL" verify \
  --repository andret30/metiscloud --channel stable \
  --bundle "$CHANNEL_WORK/metiscloud-26.12.21.04.zip" \
  --manifest "$CHANNEL_WORK/published-stable.json" \
  --public-key "$CHANNEL_PUBLIC_KEY"
```

Retain the verified payload, asset identity, sequence, commit and approval record
privately. A failed verification is a publication incident: stop further channel
announcements and investigate. Do not reuse a sequence for changed content or
point it at replacement bytes. Removing the channel file does not roll back an
installed update. Application recovery follows [Backup and recovery](backup-and-recovery.md).
Publishing this announcement alone does not establish target-side readiness.
