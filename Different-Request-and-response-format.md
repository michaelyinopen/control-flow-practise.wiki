Why create a different object structure for the request/response, and not directly use or follow closely to external party's specification?
#### Pro
- Can remove specific or esoteric data format from calling services.
- Can make sensible interpretation of the response, that is easier to consume. e.g. represent `WarrantyResponseErrors` as failures.
#### Con
- An indirection/abstraction
- Need the extra steps to convert, more code

### How request differs

- External party specific formatting (TransactionDateTime)
- Transforming RequestType and Action into Operation, for clarity to our system.
    - `Operation=Cancel` vs
    - `RequestType=Verify and Action=Cancel`
- flatten the structure. e.g. PurchaserDetail, so that it is easier to consume
- Only support one Order and one Product

### How response differs

We save the unconverted response (JSON). However the response is converted to a different format `WarrantyCaseResponse` before used by other services.

- flatten the structure
- External party specific formatting (ConformanceIndicator: YES/NO)
- Only support one Order and one Product
- Represent `WarrantyResponseErrors` from respond header differently, as failures
- handle `WarrantyProof` separately