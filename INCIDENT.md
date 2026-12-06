## Fault 1: Division by zero in uptime calculation
Symptom: The test `test_uptime_no_devices` failed with a ZeroDivisionError when calling `uptime_percent(0, 0)`.
Cause: The function checked whether total was negative but did not handle zero. This allowed the calculation to divide by zero.
Fix: Changed the condition from `total < 0` to `total <= 0` in `linkwatch.py`, returning 0.0 when total is zero or negative.
Prevent: Add automated boundary-value tests for zero, negative, and positive device counts.
