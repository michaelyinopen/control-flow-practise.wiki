This page describes of the error handling of the [Verify request](https://github.com/michaelyinopen/control-flow-practise/wiki/The-created-service#verify).\
The [Get Current Warranty Case Verification](https://github.com/michaelyinopen/control-flow-practise/wiki/The-created-service#get-current-warranty-case-verification) and [Get Warranty Proof](https://github.com/michaelyinopen/control-flow-practise/wiki/The-created-service#get-warranty-proof) should be understandable without explaination.

When all steps are successful, in the happy happy path, the warranty case has the same status across this service and all other seller's services.

However, when failure happens, we need a way to represent what happened, and what is the resulted status in our system.

## Manufacturer's record

The data of the warranty case can be updated in manufacturer's system, and create a difference in their record and our system's current status.\
Example of other causes

- We made a call to manufacturer and they processed the request, but we failed to get the response because of network issues.
- After receiving manufacturer's response, our system had a database failure when saving.

The difference can be corrected by making another verify call to the manufacturer, and there are no failures or surprises.

## Current status

The current status is the last saved "performed operation". (`Operation=Commit` has two performed operations, pre-commit verify and commit)\
It will be returned by [Get current warranty case verification](https://github.com/michaelyinopen/control-flow-practise/wiki/The-created-service#get-current-warranty-case-verification) request.\
The current status is used as the source of truth in seller's other services.

## Response `IsSuccess`

The request is only successful when

- called manufacturer's warranty service without failure, and
- everything saved, and
- the response CaseStatus is as expected for the performed operation
- the performed operation is saved and therefore updated the current status

## When `IsSuccess=false` but contains `WarrantyCaseResponse`

The response contains `WarrantyCaseResponse`, if the verify request updated the current status.\
The requesting service could be interested to know that the verify request resulted in a current status update, regardless of the request's success.\
E.g. Commit request with updated data, will result in `CaseStatus` reverted to `Claimed`. The requesting could use `IsSuccess=false` to know the Committed failed, and use the `WarrantyCaseResponse` to change the displayed status, potentially update to the new warranty amount and etc.

## Conformance Error

`ConformanceIdicator=NO` means the manufacturer had processed the call, but there are details that does not conform to their requirements, and the warranty case is not ready for transaction.

Conformance message of all levels should be displayed to the purchaser, so that they can follow the instructions to proceed.

This is not considered as a failure in our system.