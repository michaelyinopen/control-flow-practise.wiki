state transition diagram

(query vs command(Get vs Verify), having side effect or not, different symbol)

## Verify endpoint
```
POST /warranty-case
```
### Request

<table>
	<caption>Verify Warranty Case Request</caption>
	<thead>
	<tr>
		<th>Property</th>
		<th>Value</th>
		<th>Create</th>
		<th>Verify</th>
		<th>Commit</th>
		<th>Cancel</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>OrderId<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tr>
		<td>Operation</td>
		<td>Create<br>Verify<br>Commit<br>Cancel</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tr>
		<td>WarrantyCaseId</td>
		<td>string<br></td>
		<td>0</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tr>
		<td>TransactionDateTime<br></td>
		<td>DateTime</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>ProductId<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>Specification<br></td>
		<td>string</td>
		<td>0-1</td>
		<td>0-1</td>
		<td>0-1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>PurchaserFirstName<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>PurchaserLastName<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>PurchaserEmail<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>VendorFirstName<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>VendorLastName<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>VendorEmail<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>VendorPhoneNumber<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>OrderTrackingNumber<br></td>
		<td>string</td>
		<td>0</td>
		<td>0</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tbody>
</table>

### Response

<table>
	<caption>Verify Warranty Case Response</caption>
	<thead>
	<tr>
		<th>Property</th>
		<th>Value</th>
		<th>Min</th>
		<th>Max</th>
		<th>Remark</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>IsSuccess</td>
		<td>bool</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>WarrantyCaseResponse</td>
		<td><a href="#Warranty-Case-Response">Warranty Case Response</a></td>
		<td>0</td>
		<td>1</td>
		<td>Has value when the request updated the current warranty case verification in our system.<br>Can have value even if <code>IsSuccess=false</code>.</td>
	</tr>
	<tr>
		<td>FailureType</td>
		<td><a href="#Failure-Type">Failure Type</a></td>
		<td>0</td>
		<td>1</td>
		<td>Has value when <code>IsSuccess=false</code></td>
	</tr>
	<tr>
		<td>FailureMessage<br></td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Has value when there is a Failure Type</td>
	</tr>
	<tbody>
</table>

## Get current warranty case verification endpoint
```
GET /warranty-case?orderId={orderId}
```

### Response

<table>
	<caption>Get Current Warranty Case Verification Response</caption>
	<thead>
	<tr>
		<th>Property</th>
		<th>Value</th>
		<th>Min</th>
		<th>Max</th>
		<th>Remark</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>IsSuccess</td>
		<td>bool</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>WarrantyCaseResponse</td>
		<td><a href="#Warranty-Case-Response">Warranty Case Response</a></td>
		<td>0</td>
		<td>1</td>
		<td>Has value when <code>IsSuccess=true</code></td>
	</tr>
	<tr>
		<td>FailureType</td>
		<td><a href="#Failure-Type">Failure Type</a></td>
		<td>0</td>
		<td>1</td>
		<td>Has value when <code>IsSuccess=false</code></td>
	</tr>
	<tr>
		<td>IsNotFound</td>
		<td>bool</td>
		<td>0</td>
		<td>1</td>
		<td>True when <code>FailureType=GetWarrantyCaseVerificationFailure</code>, and there is no suitable warranty case of the order.</td>
	</tr>
	<tr>
		<td>FailureMessage<br></td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Has value when there is a Failure Type</td>
	</tr>
	<tbody>
</table>

## Get warranty proof endpoint
```
GET /warranty-case/warranty-proof?orderId={orderId}
```
### Response

<table>
	<caption>Get Warranty Proof Response</caption>
	<thead>
	<tr>
		<th>Property</th>
		<th>Value</th>
		<th>Min</th>
		<th>Max</th>
		<th>Remark</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>IsSuccess</td>
		<td>bool</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>IsSuccess</td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>Same as query parameter</td>
	</tr>
	<tr>
		<td>WarrantyCaseId</td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Has value when <code>IsSuccess=true</code></td>
	</tr>
	<tr>
		<td>RequestId</td>
		<td>Guid</td>
		<td>0</td>
		<td>1</td>
		<td>When <code>IsSuccess=true</code>, this is the request id of the commit call to manufacturer's warranty service.<br>When <code>IsSuccess=false</code> and <code>FailureType=GetWarrantyProofFailure</code>, this is the request id of the commit call but there is failure when getting warranty proof from our storage.<br>Otherwise, this is empty.</td>
	</tr>
	<tr>
		<td>WarrantyProof</td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Has value when <code>IsSuccess=true</code><br>Has to be include in the transaction documents.</td>
	</tr>
	<tr>
		<td>FailureType</td>
		<td><a href="#Failure-Type">Failure Type</a></td>
		<td>0</td>
		<td>1</td>
		<td>Has value when <code>IsSuccess=false</code></td>
	</tr>
	<tr>
		<td>IsNotFound</td>
		<td>bool</td>
		<td>0</td>
		<td>1</td>
		<td><ul><li><code>true</Code> when <code>FailureType=GetWarrantyCaseVerificationFailure</code>, and there is no suitable warranty case of the order</li><li>Also <code>true</Code> when <code>FailureType=GetWarrantyProofFailure</code>, and there is no suitable warranty proof of the warranty case</li><li>Otherwise empty</li></ul></td>
	</tr>
	<tr>
		<td>FailureMessage<br></td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Has value when there is a Failure Type</td>
	</tr>
	<tbody>
</table>

## Common

### Warranty Case Response
<table>
	<caption>Warranty Case Response</caption>
	<thead>
	<tr>
		<th>Property</th>
		<th>Value</th>
		<th>Min</th>
		<th>Max</th>
		<th>Remark</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>Operation</td>
		<td>Create<br>Verify<br>Commit<br>Cancel</td>
		<td>1</td>
		<td>1</td>
		<td>The operation that caused the latest update.<br>Same as request, except pre-commit Verify.</td>
	</tr>
	<tr>
		<td>OrderId</td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>Same as request</td>
	</tr>
	<tr>
		<td>WarrantyCaseId<br></td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>For a Create request, this is the value generated by the manufacturer.<br>For other request types, same as request.</td>
	</tr>
	<tr>
		<td>WarrantyCaseStatus</td>
		<td>WaitingForClaim<br>Claimed<br>Certified<br>Committed<br>Completed<br>Cancelled</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>Conformance</td>
		<td>bool</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>WarrantyEstimatedAmount</td>
		<td>decimal</td>
		<td>0</td>
		<td>1</td>
		<td>An estimation of the warranty amount</td>
	</tr>
	<tr>
		<td>WarrantyAmount</td>
		<td>decimal</td>
		<td>0</td>
		<td>1</td>
		<td>A potential final quote</td>
	</tr>
	<tr>
		<td>ConformanceMessages</td>
		<td>Conformance Message</td>
		<td>0</td>
		<td>N</td>
		<td>When Conformance is false, there will be ConformanceMessages with Level:Error.<br>There can ConformanceMessages with Level:Information or Level:Warning, in all request types.</td>
	</tr>
	<tbody>
</table>

### Failure type
<table>
	<thead>
	<tr>
		<th>Failure Type</th>
		<th>Remark</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>RequestValidationFailure</td>
		<td>The incomming request had validation errors.</td>
	</tr>
	<tr>
		<td>RequestConversionFailure</td>
		<td>Failed to use the incomming request, to create the raw request to manufacturer.</td>
	</tr>
	<tr>
		<td>GetWarrantyCaseVerificationFailure</td>
		<td>Failed to get the warranty case record from our storage. <code>IsNotFound=true</code> if the (database) query succeed but cannot find a suitable record.</td>
	</tr>
	<tr>
		<td>SaveExternalPartyRequestFailure</td>
		<td>Failed to save the raw request to manufacturer in our storage.<br>The request will not be sent to the manufacturer.</td>
	</tr>
	<tr>
		<td>GetExternalPartyRequestFailure</td>
		<td>Failed to get the raw request to manufacturer from our storage.<br><code>IsNotFound=true</code> if the (database) query succeed but cannot find a suitable record.<br>Not used at the moment.</td>
	</tr>
	<tr>
		<td>SaveExternalPartyResponseFailure</td>
		<td>Failed to save the manufacturer's raw response in our storage.<br>The request had been sent to the manufacturer, and a response was received.</td>
	</tr>
	<tr>
		<td>GetExternalPartyResponseFailure</td>
		<td>Failed to get the manufacturer's raw response from our storage.<br><code>IsNotFound=true</code> if the (database) query succeed but cannot find a suitable record.<br>Not used at the moment.</td>
	</tr>
	<tr>
		<td>SaveWarrantyProofFailure</td>
		<td>Failed to save the manufacturer's raw response's warranty proof in our storage.<br>The request had been sent to the manufacturer, and a response was received.<br>Saved as failure in our warranty case record, because not all information (warranty proof) was saved succcessfully.</td>
	</tr>
	<tr>
		<td>GetWarrantyProofFailure</td>
		<td>Failed to get the warranty proof from our storage.<br><code>IsNotFound=true</code> if the (database) query succeed but cannot find a suitable record.</td>
	</tr>
	<tr>
		<td>ResponseValidationFailure</td>
		<td>The manufacturer's raw response had validation errors.<br>The request had been sent to the manufacturer, and a response was received. The response had no <code>Network Error</code> or <code>Warranty Response Error</code>s.<br>Saved as failure in our warranty case record, because we do not use invalid data.</td>
	</tr>
	<tr>
		<td>ResponseConversionFailure</td>
		<td>The manufacturer's raw response had validation errors.<br>The request had been sent to the manufacturer, and a response was received. The response had no <code>Network Error</code>, <code>Warranty Response Error</code>s or validation errors.<br>Saved as failure in our warranty case record, because we cannot convert the response to our internal structure.</td>
	</tr>
	<tr>
		<td>SaveWarrantyCaseVerificationFailure</td>
		<td>Failed to save the warranty case record in our storage. The current status will be out of date.<br>It is garunteed that the raw request to manufacturer was saved before making the call, so the effects of the request are still tracable.<br>The next verify request that is successfully saved will correct the current status.</td>
	</tr>
	<tr>
		<td>SuccessfulConditionFailure</td>
		<td>The operation did not result in the expected case status, i.e. did not satisfy the <a href="https://github.com/michaelyinopen/control-flow-practise/wiki/Successful-condition">Successful Condition</a>. We reply <code>IsSuccessful=false</code> to our internal service.<br>Although the request had been sent to the manufacturer, and a response was received. The warranty case record in our storage is saved as successful, and the current status is updated.</td>
	</tr>
	<tr>
		<td>VerifyBeforeCommitFailure</td>
		<td>Failure in the <a href="https://github.com/michaelyinopen/control-flow-practise/wiki/Verify-request#pre-commit-verify">Pre-commit verify</a>. The inner failure type is included in the failure message.</td>
	</tr>
	<tr>
		<td>NetworkFailure</td>
		<td>Network error or unexpected exceptions in the call to manufacturer's warranty service.<br>The request had been sent but we did not receive a response.</td>
	</tr>
	<tr>
		<td>ServiceNotAvailableFailure</td>
		<td>There is a ServiceNotAvailable error in the manufacturer's raw response's header.<br>The request had been sent to the manufacturer, and a response was received.</td>
	</tr>
	<tr>
		<td>InvalidRequestFailure</td>
		<td>There is a InvalidRequest error in the manufacturer's raw response's header.<br>The request had been sent to the manufacturer, and a response was received.</td>
	</tr>
	<tr>
		<td>WarrantyServiceInternalErrorFailure</td>
		<td>There is a InternalError error in the manufacturer's raw response's header.<br>The request had been sent to the manufacturer, and a response was received.</td>
	</tr>
	</tbody>
</table>
