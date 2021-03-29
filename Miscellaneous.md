## SlugifyParameterTransformer
Api routes with `POST /warranty-case` looks nicer than `POST /warrantyCase`. Added `ControlFlowPractise.Api.SlugifyParameterTransformer` and code in `startup`'s `AddControllers()`.

## Syntax
Use nullable reference type and have constructors to initialize non-nullable properties. Did not use C# 9 features like record type because it was originally written in .NET Core	3.x and C# 8.0.

## Versioning Wiki and codebase
This Wiki and the codebase have version tags.\
In a release, add a changelog that specifies the changes between versions, and update the content of Wiki, and the version badges in README.md and Wiki's Home.md.\
If you decided to not update Wiki in a new release, adding a changelog that says Wiki not updated would be helpful.\
If you only want to include key changes in the changelog, phrases like `and more...` would be helpful.\
If the release version is different from the Wiki's stated version, the documentation might be out of date.

## Microservice

An approach to developing a single application as a suite of small services, each running in its **own process** and **communicating with lightweight mechanisms**

Characteristics of microservices that this project follows
- Componentization via Services: Separate code by having run in another process, as opposed to have a library that is called in-memory.
- Exposes a explicitly published interface (the ASP.NET Core API).
- Independently deployable: hence independent replaceable, upgradeable and scalable

<details>
<summary>
Other unused considerations
</summary>
<ul>
    <li>Share database with other services<br>
        Pro: easier to query<br>
        Con: easier to query<br>
        <ul>
			<li>the deployment will not be independent</li>
			<li>need to define "ownership" of the data</li>
			<li>couple with other services through database, not the explicitly published interface</li>
        </ul>
	</li>
    <li>Could change to provide the service asynchronoulsy because we do not know the latency of the external(manufacturer) service.
		The caller will start by sending a message, and use some kind of orchestrator to get notified by the notification message.
		This project, instead of a WebApi, will have messages handlers that listens and handles, and will send notification messages in the end.<br>
		We do not need this complexity for now.
	</li>
</ul>
</details>

## Testing
Have automatically executable xUnit tests, for each method of `ControlFlowPractice.Core.WarrantyService`.\
I use these test for some confirmation that the code works. Disinterested in the unit test/integration test dichotomy.\
Real implementations of DI injected objects are used in the tests, except `IExternalPartyProxy` is `MOQ` mocked and `DbContext`s uses localDb databases that are created and initialised every time the tests run.\

Test cases are designed to have representative success and failure test case for each method.\
To reduce the volume of code/test case data, the test cases do not cover all variations. There are just enough test cases to confirmation that the code works, and have the ability to reproduce all variations by small modifications on the test cases.

## My thoughts

### Things that are well
- The result type made the control flow explicit and clear.
- The specification documentations are difficult to write, but makes the usage clear. Hopefully in the future when there are changes, these documents can be used for comparison and highlight design changes.\
(The process writing documentation helps me think rethink the project)


### Things that are dumb, unresolved
- Way too much time spent on these documentation, probably will not used for anything important, lack of documentation is not deadly.\
    - 3361 C# LOC vs\
    - 1221 Wiki non-empty lines
