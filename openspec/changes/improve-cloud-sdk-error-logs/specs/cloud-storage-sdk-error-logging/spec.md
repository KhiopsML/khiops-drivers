# Spec Delta

## Purpose

Provides actionable diagnostics for failed GCS and S3 SDK operations while keeping sensitive authentication data and request payloads out of driver logs.

## ADDED Requirements

### Requirement: SDK failures include actionable diagnostic context
When a GCS or S3 SDK operation fails, the driver SHALL log the operation, relevant bucket and object or prefix, and the provider's available error details unless an existing log entry already provides that information.

#### Scenario: GCS operation fails
- **WHEN** a GCS SDK operation fails and its current log lacks actionable details
- **THEN** the driver logs the operation, bucket and object or prefix, and the available status code, reason, and message

#### Scenario: S3 operation fails
- **WHEN** an S3 SDK operation fails and its current log lacks actionable details
- **THEN** the driver logs the operation, bucket and object or prefix, and the available error type, exception name, and message

#### Scenario: Existing error log is already detailed
- **WHEN** a failed SDK operation already emits a log with its operation, resource context, and provider error details
- **THEN** the driver does not emit a duplicate detailed error entry for that failure

### Requirement: Failures during stream consumption and list iteration are logged
When an SDK-provided stream or list result reports a failure during consumption, the driver SHALL log the operation, resource context, and provider error details available at that point. A stream-state failure without a provider error object SHALL still be identified as a read failure without fabricated provider fields, and a stream or list error SHALL NOT be treated as successful completion.

#### Scenario: GCS stream read fails
- **WHEN** a GCS stream reports an error while its contents are being read
- **THEN** the driver logs the read operation, bucket and object, and the available status code, reason, and message

#### Scenario: GCS list iteration reports an error
- **WHEN** advancing a GCS list reader produces an error status
- **THEN** the driver logs the list operation, bucket and prefix, and the available status code, reason, and message instead of silently returning a generic failure

#### Scenario: S3 response stream reports a read failure
- **WHEN** an S3 response stream reports a failure while its contents are being read
- **THEN** the driver logs the read operation, bucket and object, and any provider error details exposed by the result

#### Scenario: S3 list page fails during iteration
- **WHEN** an S3 list-page SDK call fails while traversing a listing
- **THEN** the driver logs the list operation, bucket and prefix, and the available error type, exception name, and message, and does not report the listing as complete

### Requirement: SDK failure logs exclude sensitive request data
The driver SHALL NOT include credentials or request payload contents in SDK failure logs.

#### Scenario: Failure occurs with authenticated request data
- **WHEN** an authenticated GCS or S3 SDK request fails
- **THEN** the failure log contains no credentials or request payload contents
