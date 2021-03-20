This project exposes 3 http endpoints to
1. Verify
1. Get current warranty case verification
1. Get warranty proof

## Verify

## Get current warranty case verification

## Get warranty proof

## Other capabilities

- Record keeping of the Verify requests that this project received
- Trace all requests made to manufacturer's warranty service (Read database directly)

## Possible extension

- use saved the data for a scheduled error report
- use information for a retry mechanism

// move to have each concept as a different page
## Key concepts and design decisions

### Operation

### Project structure
Separate project with considerations of

1. Build
2. Deployment
3. Logical
4. Test

E.g. Data will be separated into a different project, because it handles a concern that other parts of solution do not care. Also separately testable.

#### Projects
* Api
* Common
* Core
* Data
    * Budget
    * Comprehensive
* ExternalParty (has proxy to act as the substitute)

Not have a Client project (that other service use to call this service), to avoid coupling between this project and consumer services.
Also it is unavoidable to manually track what models are exposed and what was updated.\
Instead, provide the specification of http endpoints and request/response format.