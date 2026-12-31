# Tasks

## 1. GCS failure diagnostics

- [x] 1.1 Audit GCS SDK calls, stream reads, and list-reader advancement; improve sparse failure logs with operation, bucket/object-or-prefix, and available status code, reason, and message, and verify reported consumption failures use the failure path.
- [x] 1.2 Add or update focused GCS tests for stream-read and list-iteration status failures, asserting detailed context is logged, failures are not reported as successful completion, and sensitive request data is excluded.

## 2. S3 failure diagnostics

- [x] 2.1 Audit S3 SDK calls, response-stream reads, and each list-page outcome; improve sparse failure logs with operation, bucket/object-or-prefix, and available error type, exception name, and message, and verify reported consumption failures use the failure path.
- [x] 2.2 Add or update focused S3 tests for response-stream and paginated-list failures, asserting available details and context are logged, failures are not reported as successful completion, and sensitive request data is excluded.

## 3. Cross-driver verification

- [x] 3.1 Run the targeted GCS and S3 test suites and review stream/list failure paths to confirm provider diagnostics, resource context, and failure signaling are consistent across both drivers.
