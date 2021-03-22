This project exposes 3 http endpoints to
1. Verify
1. Get current warranty case verification
1. Get warranty proof

## Verify

Makes call(s) to manufacturer's warranty service, and recording and saving what happens.\
We classified the `operation`s that seller's services need
- [[Create|Create Operation]]
- [[Verify|Verify Operation]]
- [[Commit|Commit Operation]]
- [[Cancel|Cancel Operation]]

They correspond to the combinations of `RequestType` and `Action` of the external call.

## Get current warranty case verification

## Get warranty proof

## Other capabilities

- Record keeping of the Verify requests that this project received
- Trace all requests made to manufacturer's warranty service (Read database directly)

## Possible extension

- use saved the data for a scheduled error report
- use information for a retry mechanism