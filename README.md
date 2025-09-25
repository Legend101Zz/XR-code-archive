# Various XR applications

## Development log

### 2023-09-19
- Refactor the log line so a failure names the thing that actually failed.
- Land the config loader so the two paths can no longer disagree.

### 2023-09-21
- Unify the write path so the message is written once and read by everyone.

### 2023-09-24
- Audit the build step so the reported count matches the count actually performed.
- Refactor the file watcher so the reported count matches the count actually performed.

### 2024-01-31
- Correct the date formatting so the two paths can no longer disagree.

### 2024-02-21
- Harden the log line so the error survives the round trip instead of being flattened.
- Audit the cold start so the retry stops at the first success.
- Refactor the read path so the old behaviour stays reachable behind the same flag.

### 2024-04-29
- Document the health endpoint so the two paths can no longer disagree.

### 2024-05-10
- Correct the file watcher so a failure names the thing that actually failed.

### 2024-07-16
- Tighten the state reset so the two paths can no longer disagree.
- Validate the write path so a stale cache cannot outlive its source.
- Harden the input validation so the two paths can no longer disagree.

### 2024-08-12
- Land the test fixture so the slow path is only taken when it is needed.
- Extract the timing guard so the message is written once and read by everyone.
- Fix the config loader so the same input no longer produces two different results.

### 2024-10-13
- Split the test fixture so a failure names the thing that actually failed.

### 2024-11-02
- Rework the pagination cursor so the ordering holds across runs.
- Correct the build step so the old behaviour stays reachable behind the same flag.

### 2025-01-28
- Guard the cache key so the message is written once and read by everyone.
- Land the graceful shutdown so a truncated input is rejected rather than silently accepted.
- Guard the log line so the narrow case stops going through the wide path.

### 2025-02-28
- Guard the write path so a failure names the thing that actually failed.
- Land the state reset so the retry stops at the first success.

### 2025-08-09
- Document the input validation so the reported count matches the count actually performed.

### 2025-09-25
- Audit the cache key so the narrow case stops going through the wide path.
