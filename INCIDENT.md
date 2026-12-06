## Fault 1: Division by zero in uptime calculation
Symptom: The test `test_uptime_no_devices` failed with a ZeroDivisionError when calling `uptime_percent(0, 0)`.
Cause: The function checked whether total was negative but did not handle zero. This allowed the calculation to divide by zero.
Fix: Changed the condition from `total < 0` to `total <= 0` in `linkwatch.py`, returning 0.0 when total is zero or negative.
Prevent: Add automated boundary-value tests for zero, negative, and positive device counts.

## Fault 2: Incorrect HTTP status code for devices down
Symptom: The test `test_status_code` expected HTTP 503 when devices were down, but the function returned HTTP 500.
Cause: The `status_code()` function in `linkwatch.py` returned 500 when the summary contained down devices, contrary to its documented behavior.
Fix: Changed the return value from 500 to 503 in `linkwatch.py`.
Prevent: Add automated tests that verify the expected HTTP status codes for healthy and unhealthy device summaries.

## Fault 3: Docker seed label declared before build argument
Symptom: The Docker image seed label did not contain the expected seed value.
Cause: The Dockerfile referenced `$SEED` in a LABEL instruction before declaring the SEED build argument.
Fix: Moved `ARG SEED=26` above the LABEL instruction in Dockerfile.
Prevent: Declare build arguments before using them in Dockerfile instructions.
