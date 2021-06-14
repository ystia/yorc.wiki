# Workflows steps replays on error

## Status

This design document is in the `work in progress` status.



## Context

When running workflows and specially longest ones a failure happening at the almost final steps could be very frustrating.
In order to mitigate this Yorc currently ship a feature that allow to manually fix a failed step and use the REST API to mark this
step as `DONE`. Then another endpoint allows to resume a failed workflow. This way the workflow can run the successors steps of the failed one and finish in success.

This is useful when a manual fix is possible but we will sometimes want to replay the failed step using Yorc in case of an intermittent network error for instance. This is currently not supported by Yorc and the purpose of this document is to defined how we should implement it.

One important point that should be taken into account in this design spec is that we do not want to introduce a breaking change into the Yorc API.

## Decision

What is the change that we're proposing and/or doing?

TODO

## Consequences

What becomes easier or more difficult to do because of this change?

TODO