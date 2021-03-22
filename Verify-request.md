We classified the operations that seller's services need into 4 `WarrantyCaseOperation`s.

## Create
Creates the warranty case for the order, manufacturer generates the warranty case id.

## Verify
Creates the warranty case for the order, manufacturer generates the warranty case id.

## Commit
Called during transaction, notifies manufacturer that we have reserved money from purchaser, and are committed to pay the price of warranty. We will send the `OrderTrackingNumber` and manufacturer will respond with the warranty proof, which will be needed in transaction documents.

Pre-commit verify

// link to successful condition

## Cancel
Creates the warranty case for the order, manufacturer generates the warranty case id.

// link to successful condition