Separate project with considerations of

1. Build
2. Deployment
3. Logical
4. Test

E.g. Data will be separated into a different project, because it handles a concern that other parts of solution do not care. Also separately testable.

## Projects
* Api
* Common
* Core
* Data
    * Budget
    * Comprehensive
* ExternalParty (has proxy to act as the substitute)

Not have a Client project (that other services use to call this service), to avoid coupling between this project and consumer services.
Also it is unavoidable to manually track what models are exposed and what was updated.\
Instead, provide the specification of http endpoints and request/response format.