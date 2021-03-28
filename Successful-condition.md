Each performed operation will have its expected response from the manufacturer, if unsatisfied, means the performed operation is a failure.

Success Condition
| Operation  | Expected Indicator | Expected CaseStatus | Expected |
|------------|--------------------|---------------------|----------|
| Create | - | - | WarrantyCaseId generated (Validation) |
| Verify | - | - | -
| Verify before Commit | Yes (Validation) | Certified (or above) | WarrantyAmount not null (Validation)
| Commit | Yes (Validation) | Committed (or Completed) | WarrantyAmount not null, have WarrantyProof (Validation)
| Cancel | - | Cancelled

Expected CaseStatus is not checked by validation, it is checked by successful condition.