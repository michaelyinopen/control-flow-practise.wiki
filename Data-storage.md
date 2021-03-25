This project has two databases

1. Comprehensive Database stores
    1. Warranty Case Verification. Each record is a performed operation, regardless of success or failure.
    2. Warranty proof
2. Budget Database stores
    1. All requests sent to manufacturer's warranty service
    2. All responses from the manufacturer

## Log style
All saves are inserting a new row, and there are no updates

- (E.g. Warranty Case Verification) Keep traceable records of all performed operations.\
Usually one request has one performed operation, but the `Commit` request that has two performed operations: pre-commit verify and commit.
- Write only operations, and will not be concurrency blocked.
- Last write wins.

## `data project`s

- Exposes dbContext directly.
- Does not hide that we use relational database and Entity Framework Core, from `core project`.
- `data model` has Database/EF Core/persistence specific details, e.g. the Id.
- There is no 1-1 mapping between `data model` and `common model`. `WarrantyService` implements the conversion for each specific usage.
- `core project` has wrappers e.g. `ComprehensiveDataWrapper` to
    - remove using ComprehensiveDataDbContext from other parts of `core project`
    - catch exception and return failure `Result`

## Store warranty proof

Warranty Case Verification and Warranty proof are saved by separate updates to the database.\
To get warranty proof, first query Warranty Case Verification, then query Warranty proof.

<details>
<summary>Alternatives that could work but we (intentionally or retroactively) chose not to</summary>

<ul>
<li>Querying WarrantyProof directly, but using two queries are more failure proof (saved in one table but not the other).</li>
<li>Saving in one update.<br>Why not?<br>To keep saving Warranty Case Verification as simple as possible.<br>Also to isolate saving warranty proof into its own step.</li>
</ul>
</details>

## Stored data design

- Database generated Id and created datetime.

- Configuration in `DbContext.OnModelCreating` to store enum as string.

- Warranty Case Verification, Warranty proof, Raw request and raw response can be correlated by the requestId.

- JSON string columns\
We store serialized JSON in a string column, e.g. `WarrantyCaseVerification.ConvertedResponse`.\
On the other hand, data for indexing, querying or data that have meaning on their own, has their own columns.\
Other useful information from the JSON can also be saved in their own columns/ FK tables, but there is no need for now.
    - Pro
        1. Do not need to create columns/ FK tables for the complex structure, and the data in JSON are meaningless on their own
        1. No need to change database schema if structure of data changes
    - Con
        1. Serialize /deserialize when saving
        1. Cannot/difficult to query data in the JSON
        1. Complexity to migrate data, when changing structure of data in the JSON

## Index strategy

Created multiple-column indexes for the queries. 

<details>
<summary>Useful link about index</summary>

<blockquote>
With direct equalities on each of the columns in the key of the index, we can sort by the last column in the index.

Unfortunately, this doesn’t work if we…

Have an incomplete WHERE clause
Our WHERE clause has inequalities (ranges) in it
By incomplete WHERE clause, I mean one that doesn’t utilize all of our index key columns, and by inequalities I mean >, >=, <, <=, and <>.
</blockquote>
https://www.brentozar.com/archive/2018/04/index-key-column-order-and-supporting-sorts
</details>
