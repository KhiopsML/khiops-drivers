# Design

## Context

See proposal.md for motivation and specs/cloud-storage-sdk-error-logging/spec.md for required behavior. GCS calls expose `google::cloud::Status` through result objects, streams, and list-reader entries. S3 calls expose typed errors through outcomes; response bodies are streams and paginated listing makes an SDK call for each page. Some current consumers check failures only on the initial call, or log a generic message after a later read/iteration error.

## Goals / Non-Goals

**Goals:**
- Keep diagnostics close to the SDK failure handling point, where provider error details are available.
- Use the native error fields from each SDK and attach the attempted operation and resource context.
- Detect SDK-reported failures during stream reads and list traversal, and avoid treating those failures as successful completion.
- Preserve existing failure handling and avoid repeating details already logged for the same failure.

**Non-Goals:**
- Introduce a shared cross-provider error abstraction or change SDK configuration.
- Log credentials, request payloads, or unrelated non-SDK validation failures.
- Catch arbitrary C++ exceptions; this change covers SDK-reported outcomes, statuses, and stream error states.

## Decisions

- **Keep provider-specific diagnostics.** For GCS, use status code, error-info reason, and message when available. For S3, use error type, exception name, and message. A shared formatter was considered, but the SDK error types and fields differ; separate, direct logging preserves useful native information and avoids a new abstraction.
- **Add context where each error is handled.** Include the failing operation and bucket plus object or prefix. This is more actionable than logging only the provider message. Do not log request payloads or credentials.
- **Check consumption-time failures.** Inspect GCS stream/list-reader status after reads and while advancing list results. Inspect S3 stream state after reading and check every paginated list outcome, not only the first page. When only a stream error state is available, log the failed read and resource context without inventing AWS error fields.
- **Improve sparse logs rather than duplicate detailed ones.** Review failure branches across operations and add missing context or provider fields at the point where they are available. Keep existing detailed entries, and avoid adding a second detailed log in a caller when a helper has already logged the failure.
- **Preserve established failure handling.** Keep existing error return paths; when an SDK-reported stream or list failure is newly detected during consumption, report it as a failure rather than successful completion.

## Risks / Trade-offs

- [Bucket and object identifiers may reveal storage naming information] -> Include only the resource context needed to identify the failed call; never include credentials or request payloads.
- [Logging both in helpers and callers could create duplicate entries] -> Keep the detailed entry at the lowest layer with the SDK error and avoid repeating it in callers.
- [Provider errors can omit optional fields] -> Log fields available from the returned error/status and do not replace missing values with fabricated success-shaped details.
- [A stream error state may not carry provider-specific error fields] -> Log the operation, resource, and stream-read failure state; do not fabricate an SDK error code or message.
