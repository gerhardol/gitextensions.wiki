If/when a synchronous invocation is changed to asynchronous, keep the following sequence in mind:

1. Refresh triggered by action on main thread
1. Refresh operation runs asynchronously
1. At the end of the refresh operation, code switches back to the main thread and updates the UI.

In this sequence, a `CancellationToken` will need to be obtained in step 1 (via `CancellationTokenSequence`), and then provided in step 3 as an argument to `SwitchToMainThreadAsync`. This approach provides protection¹ against race conditions where multiple refresh operations are running, by ensuring the last UI update corresponds to the last refresh triggered in step 1. For most read-only "refresh" operations, this approach covers a user's expectations.

¹ This protection should probably have a name. It's not the only form of protection, and makes an assumption about the asynchronous operation which is critical to understand. Specifically, while it prevents the reordering of step 3 with respect to step 1, it does not prevent the reordering of step 2. If step 2 has a strict ordering requirement, e.g. a Reset API Key operation that displays the current API key as a one-time password, you definitely would not want to use this approach because it would allow a stale password to be shown in the UI.