This project exposes 3 http endpoints to other services in seller's system
1. Verify
1. Get current warranty case verification
1. Get warranty proof

## Verify

Makes call(s) to manufacturer's warranty service, while recording and saving what happens.\
We classified the `operation`s that seller's services need
- [Create](https://github.com/michaelyinopen/control-flow-practise/wiki/Verify-request#create)
- [Verify](https://github.com/michaelyinopen/control-flow-practise/wiki/Verify-request#verify)
- [Commit](https://github.com/michaelyinopen/control-flow-practise/wiki/Verify-request#commit)
- [Cancel](https://github.com/michaelyinopen/control-flow-practise/wiki/Verify-request#cancel)

They correspond to combinations of `RequestType` and `Action` of the external call.

[Diagram of Verify](https://github.com/michaelyinopen/control-flow-practise/wiki/Control-flow-diagrams#getcurrentwarrantycaseverification)

## Get current warranty case verification

Returns the current status of the warranty case of the order. The current status is the source of truth in our system.

The current status always comes from a successful call to manufacturer's warranty service.

<details>
  <summary>When the current status is not updated to manufacturer's records</summary>

The current status will be different from the manufacturer's records, because of actions done in manufacturer's system. We will need to call manufacturer's warranty service to get the latest.

The difference can also be caused by  a failure in this service, that happened after a call to the manufacturer.\
e.g. This service requested manufacturer and received a successful response, but failed to save the result due to our database failure. The manufacturer's records will have the latest `CaseStatus`, but is not reflected in our system.\
The manufacturer's warranty service and our request endpoints are designed to be retry-able. So we will need to make the verify call again, until the latest response is saved successfully, and becomes the updated truth in our system.
</details>

[Diagram of Get current warranty case verification](https://github.com/michaelyinopen/control-flow-practise/wiki/Control-flow-diagrams#getcurrentwarrantycaseverification)

## Get warranty proof

Returns the warranty proof provided by manufacturer's response of a commit call. We include this in the transaction documents.

[Diagram of Get warranty proof](https://github.com/michaelyinopen/control-flow-practise/wiki/Control-flow-diagrams#getwarrantyproof)

## Other capabilities

- Record keeping of the Verify requests that this project received
- Trace all requests made to manufacturer's warranty service (Read database directly)

## Possible extension

- use saved the data for a scheduled error report
- use information for a retry mechanism

## Abstracted away from other parts of our system
- RequestId
- Saving of the current status, and the history in our system
- Saving of the raw request and responses to manufacturer's warranty service
