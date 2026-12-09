# Insurance Refill Updates

This public repository contains **update metadata and SHA-256 integrity-verified patch packages only** for the Insurance Refill Desktop Google Drive channel.

The application source code and credentials remain in the private source repository. Never commit tokens, OAuth credentials, databases, customer data, or application source code here.

## Stable update manifest

Manifest URL:

`https://raw.githubusercontent.com/Ph-Mohamed-Adel/Insurance-Refill-Updates/main/google-drive/stable/latest.json`

Patch packages are stored under:

`google-drive/stable/packages/`

Each manifest patch entry describes a direct transition from one installed version to the next supported version. Older entries are retained so clients can apply successive updates when they have skipped releases. After applying an intermediate patch and restarting, the user can check again to continue.

## Manifest contract (schema version 1)

- `schemaVersion`: integer, currently `1`.
- `productId`: `InsuranceRefill.Desktop.GoogleDrive`.
- `track`: `google-drive`.
- `latestVersion`: latest published application version.
- `publishedAt`: UTC ISO-8601 timestamp.
- `patches`: historical patch entries containing:
  - `fromVersion`, `toVersion`
  - `fileName`, `downloadUrl`
  - `sizeBytes`, `sha256`
  - `minimumUpdaterVersion`

The desktop client validates the manifest identity, HTTPS download host and path, package size, SHA-256, patch identity/version range, and safe payload paths. The standalone updater independently validates the embedded patch manifest and every payload hash before changing installed files, and retains its backup/rollback behavior.
