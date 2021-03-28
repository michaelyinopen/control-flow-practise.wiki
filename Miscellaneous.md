SlugifyParameterTransformer

## My thoughts

### Things that are remarkably well

### Things that are dumb, unresolved
- Way too much time spent on this documentation, probably will not used for anything important, lack of documentation is not deadly.

## Microservice vs library

List the characteristics

library vs WebApi vs message and orchestrator
Should be asynchronous because do not know latnecy of external service

in transaction service vs
Standalone process vs
standalone message handler + Notification (in the same process)

If standalone, share database? Can share but only this service can write.

Synchronous vs asynchronous

Does consumer wait to continue? Should not, because it depends on the response time of an external service.
message and orchestrator is the way to go

Why not micro-service?
does not built around a business functionality/business capability (ambiguous), only a step in creating transaction
Add a latency to tightly-coupled services, just for the clear interface. Distributed monolith.
Operation and deploy complexity

Monolith in terms of change in this will have to updagte that
Drop the word microservice, to avoid debating the terminology

Why yes?
Still have a service boundry
deploy
startup
failure
resource
scale
observable

Startup project for ef core...
If library, beed to specify where and how to add connection string?
Friend assemblies? to limit the public? No! so troublesome! Need to expose members for DI anyways.

Does it have to be two separate executables?

Web service vs microservice

Microservice
An approach to developing a single application as a suite of small services, each running in its **own process** and **communicating with lightweight mechanisms**

a way to modularize the software
**Componentization via Services**

libraries as components that are linked into a program and called using in-memory function calls, while services are out-of-process components who communicate with a mechanism such as a web service request, or remote procedure call.

Most languages do not have a good mechanism for defining an explicit **Published Interface**.

**independent replacement and upgradeability**

A business capability represents what a business does in a particular domain to fulfill its objectives and responsibilities.

**Deploy scale resource tech stack**

## Syntax
use nullable reference type and have constructors to initialize non-nullable properties, because cannot use C# 9 features like record type

Functional Programming?


## Versioning Wiki and code base
This Wiki and the code base have version tags.\
In a release, add a change-log that specifies the changes between versions, and update the content of Wiki, and the version badges in README.md and Wiki's Home.md.\
If you decided to not update Wiki in a new release, adding a change-log that says Wiki not updated would be helpful.\
If only want to include key changes in the change-log, phrases like `and more...` would be helpful.\
If the release version is different from the Wiki's stated version, the documentation might be out of date.