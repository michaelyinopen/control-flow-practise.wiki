We classified the operations that seller's services need into 4 `WarrantyCaseOperation`s.

## Create
Creates the warranty case for the order, the manufacturer generates the warranty case id.

## Verify
Called at any stage to get the latest case status from the manufacturer.

Called when preparing the transaction for
- Provide the warranty case's information to the manufacturer
- Provide updated information to the manufacturer
- Let the manufacturer verify the data
- Ask for the warranty amount estimate and the final quote
- Check for updates because of actions on the manufacturer's side

## Commit
Called during the transaction, notifies the manufacturer that we have reserved money from the purchaser, and are committed to pay the warranty amount. We will send the `OrderTrackingNumber` and the manufacturer will respond with the warranty proof, which will be needed in transaction documents.

### Pre-commit verify
When handling one Commit request from our internal service, we will send two external calls to manufacturer's warranty service. First we will make a verify call, and check that the response has case status `Certified`, then make the commit call.

Reason

- Commit call will only succeed if the case status in manufacturer's record is `Certified` or above
- The pre-commit verify call can get the updated status in manufacturer's record
- If there is a change in data in our system, the pre-commit verify call will get the response with case status reverted to `Claimed`, and will prevent us from sending a commit call that is doomed to fail.
- (Does not totally prevent a commit call when case status is not `Certified` in race-conditions, but helps. Even if a commit call fails because of it, the recovering step is always a verify call.)

The request is only successful if the pre-commit verify call and the commit call both succeed and both passed the [[Successful condition]]. In the end, the case status will be `Committed` or above.

## Cancel
Cancels the warranty case for the order from our system and the manufacturer's system.

The request is only successful when the response has case status `Cancelled`. See [[Successful condition]].