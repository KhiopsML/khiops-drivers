# Proposal

## Why

Failures from the GCS and S3 SDKs are not consistently diagnosable from the driver's logs: some paths emit only a generic failure or message, making it difficult to identify which storage operation and resource failed. Enriching those logs with provider-native error details and resource context will make failures actionable without changing driver behavior.

## What Changes

- Add operation and bucket/object-or-prefix context to GCS and S3 SDK failure logs that currently lack useful detail.
- Include GCS status code, reason, and message, or S3 error type, exception name, and message, as applicable.
- Detect and log SDK-reported failures surfaced while consuming response streams or iterating list results/pages, not only failures returned by the initial SDK call.
- Preserve existing detailed failure logs and avoid duplicate error entries; do not log credentials or request payloads.
- Preserve existing failure handling where already present, and do not treat newly detected SDK-reported stream or list failures as successful completion.

## Capabilities

### New Capabilities

- `cloud-storage-sdk-error-logging`: Actionable diagnostics for failed GCS and S3 SDK operations.

### Modified Capabilities

None.

## Impact

- Affects GCS and S3 driver error-handling and logging paths.
- No public API, dependency, or storage behavior changes.
