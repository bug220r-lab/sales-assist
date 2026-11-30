# Recovering an interrupted campaign step

A local campaign step holds the store's OS activity lock from admission through its final commit. The OS releases the lock if the process exits. Pause or resume can clear an abandoned busy flag while holding both the activity lock and a workspace write transaction. The worker ID records participation in this protocol. An older worker can still be active without this lock, so its busy flag requires reconciliation with that worker.

Recovery retains the intent, receipt, hold, and audit rows. A recorded intent with no receipt or hold continues to block creation. A crash before intent creation allows the untouched record to proceed after resume.
