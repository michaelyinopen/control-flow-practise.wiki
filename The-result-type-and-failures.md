## Result

Created a `Result` class to unify the representation of a success-or-failure result.
- If the result is successful, `Result.IsSuccess` will be `true`, and `Result.Success` can contain an object.
    - Created a `Unit` class to represent a successful result without a returned value.
- If the result is NOT successful, `Result.IsSuccess` will be `false`, and `Result.Failure` will contain an `IFailure` object, that can contain more information.

_Note Success object has to be reference type because of C# restriction that nullable type need to have `class` or `struct` generic restriction. C#9 will have a solution for this.\
Because of this, `SuccessNull` was implemented, because i could not use `Result<VerifyWarrantyCaseResponse?, TFailure>`._

## Failure
- `FailureType` enum,\
Different `FailureType`s represents the kind of error that happened.\
`FailureType` and can imply which step the failure occurred, e.g. `ControlFlowPractise.Core.FailureClassification`.
- `IFailure` interface (that has `FailureType` and `Message`), and
- Concrete `IFailure` classes for each `FailureType`\
Concrete `IFailure` classes specifies what additional information that the failure has. E.g. `GetWarrantyProofFailure` has an `IsNotFound` value.

## Functional Programming
..