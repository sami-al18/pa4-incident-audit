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

## Fault 4: Incorrect Docker Compose image tag
Symptom: The Compose service referenced an image tagged with seed-33 instead of the assigned seed-26.
Cause: The image name contained an incorrect seed number, making it inconsistent with the build argument and the project's CI/CD image naming convention.
Fix: Changed the image tag in compose.yaml from bytown-linkwatch:seed-33 to bytown-linkwatch:seed-26.
Prevent: Use a shared seed variable for image tags across Docker Compose and CI/CD configurations.

## Fault 5: Jenkins builds image before running tests
Symptom: The Jenkins pipeline builds the Docker image before executing the test stage.
Cause: The Build image stage was placed before the Test stage, allowing an image to be built even when the application tests would fail.
Fix: Reordered the Jenkins stages so that testing completes before the Docker image is built.
Prevent: Make packaging stages depend on successful test execution.

## Fault 6: Incorrect Ansible inventory group
Symptom: The Ansible playbook targets a group named webservers, but the inventory defines the managed hosts under the web group.
Cause: The hosts value in site.yml does not match the group name in inventory.ini, so Ansible cannot target the intended hosts.
Fix: Changed hosts from 'webservers' to 'web' in ansible/site.yml.
Prevent: Validate playbook host patterns against the inventory before deployment using ansible-inventory and ansible-playbook syntax checks.

## Fault 7: Incorrect Ansible creates path
Symptom: The Ansible startup task checks for /tmp/linkwatch.out, but the application writes its output file to the application directory.
Cause: The creates parameter points to a different location than the file created by the startup command. This prevents Ansible from correctly detecting whether the startup command has already run.
Fix: Changed creates to "{{ app_dir }}/linkwatch.out" in ansible/site.yml.
Prevent: Keep command output paths and Ansible creates checks consistent, and validate idempotency during playbook testing.

## Fault 8: Ansible restart handler can terminate its own shell
Symptom: The restart handler may terminate the shell executing the restart command before the application can be started again.
Cause: The pkill -f server.py pattern can match the shell command line containing server.py, causing the restart command to terminate itself.
Fix: Changed the process matching pattern to pkill -f '[s]erver.py' and added || true so the restart continues when no existing process is found.
Prevent: Use process-matching patterns that exclude the management command itself and test restart handlers before deployment.

