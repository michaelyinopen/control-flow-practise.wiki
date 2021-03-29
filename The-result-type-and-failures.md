## Result

Created a `Result` class to unify the representation of a success-or-failure result.
- If the result is successful, `Result.IsSuccess` will be `true`, and `Result.Success` can contain an object.
    - Created a `Unit` class to represent a successful result without a returned value.
- If the result is NOT successful, `Result.IsSuccess` will be `false`, and `Result.Failure` will contain an `IFailure` object, that can contain more information.

_Note Success object has to be reference type because of C# restriction that nullable type need to have `class` or `struct` generic restriction. C#9 will have a solution for this.\
Because of this, `SuccessNull` was implemented, because i could not use `Result<VerifyWarrantyCaseResponse?, TFailure>`._

## Failure
Created
- `FailureType` enum,\
`FailureType` represents the kind of failure that happened.\
`FailureType` can imply which step the failure occurred, e.g. see `ControlFlowPractise.Core.FailureClassification`.
- `IFailure` interface (that has `FailureType` and `Message`), and
- A concrete `IFailure` class for each `FailureType`\
Concrete `IFailure` classes specify what additional information that a failure has. E.g. `GetWarrantyProofFailure` has an `IsNotFound` value; `SuccessfulConditionFailure` has `WarrantyCaseResponse`.

## Functional Programming
Some of the concepts used comes from Functional Programming, like `Result` and `Unit`, but the code mostly does not follow FP paradigms, e.g. side effects, imperative.

`Result` does not have the map, bind or other functions that are required in a monad. It merely carries the Success/Failure result, and all the "glue code" that connects the results together are explicitly written for each usage.

The intention is to use the easiest(most familiar to me) way to leveraging the clarity that `Result` provides.

### Common pattern: skip subsequent steps if failure

Consider a function that returns `Result`
1. Run the first step (another function that returns `Result`)
    - if the result is success, continue to the next step
    - if the result is failure, early return the failure, the rest of the steps are not executed.
1. Run next step, similar to the first step. (could use the success result of the first step as parameters)
1. ...
1. Return a success result

### Common pattern: Result as input

A method could take a `Result` as input parameter, and decide the execution according to `IsSuccess`.

### Also used other ways specific to the situation