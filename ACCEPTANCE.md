# Isolated control host: synthetic acceptance only

This is a generic protection test. No real credentials, private data, external calls, checkout, or deployment code are permitted.

Before accepting the environment:
- Verify active default-branch rules, no bypass, and independent approval of the latest changes.
- Verify the environment permits only main, requires an authorized reviewer distinct from the run initiator, prevents self-review, and disallows administrator bypass.
- Set the disposable environment secret CONTROL_CANARY to synthetic-environment-test-v1. This is intentionally public test data, not a credential.
- With a separately authorized initiating identity, dispatch one run, observe that no job starts before approval, reject it, and verify no execution occurred. Dispatch a fresh run and approve it using the distinct reviewer. Verify the exact success marker.
- Verify the branch restriction in the environment settings itself. The workflow's branch guard alone does not prove the environment restriction.
- Remove the disposable value after acceptance. A successful canary alone is not evidence of reviewer independence. No real credential or deployment may be added before a separate security review.
