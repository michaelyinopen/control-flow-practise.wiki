> These are made up specifications that this project has to integrate with.\
> Supposedly, the request/response format is not controlled by us, so our design and implementation has to account for these hard requirements.

The manufacturer provided one http endpoint (POST only) that the seller can call. The type of request is derived from the body. To complete one transaction, the seller has to make several requests.

## Case Status
* WaitingForClaim
* Claimed
* Certified
* Committed
* Completed
* Cancelled

## Call sequence
[[/images/External-Party-Call-Sequence-sized.svg|alt=External Party Call Sequence]]

## The Request

<table>
	<caption>Warranty Request</caption>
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
		<td>RequestId</td>
		<td>UUID</td>
		<td>1</td>
		<td>1</td>
		<td>Seller generated UUID</td>
	</tr>
	<tr>
		<td>RequestType</td>
		<td>Verify<br>Commit</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>Action</td>
		<td>Cancel</td>
		<td>0</td>
		<td>1</td>
		<td>For a Cancel request only</td>
	</tr>
	<tr>
		<td>WarrantyCaseId</td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Empty for creating the warranty case,<br>required for all other requests.</td>
	</tr>
	<tr>
		<td>TransactionDate</td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>convert to AEDT with format yyyy-MM-ddThh:mm:ssK<br>e.g. 2021-03-04T11:52:00+11:00<br>Required except for a Cancel request.</td>
	</tr>
	<tr>
		<td>OrderDetails</td>
		<td>Order Detail</td>
		<td>0</td>
		<td>1</td>
		<td>Required except for a Cancel request.</td>
	</tr>
	<tbody>
</table>

<table>
	<caption>Order Detail</caption>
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
		<td>OrderId</td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>ProductDetails</td>
		<td>
			<table>
				<caption>Product Detail</caption>
				<thead>
				<tr>
					<th>Property</th>
					<th>Value</th>
					<th>Min</th>
					<th>Max</th>
				</tr>
				</thead>
				<tbody>
				<tr>
					<td>ProductId</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tr>
					<td>Specification</td>
					<td>string</td>
					<td>0</td>
					<td>1</td>
				</tr>
				</tbody>
			</table>
		</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>PurchaserDetail</td>
		<td>
			<table>
				<caption>Purchaser Detail</caption>
				<thead>
				<tr>
					<th>Property</th>
					<th>Value</th>
					<th>Min</th>
					<th>Max</th>
				</tr>
				</thead>
				<tbody>
				<tr>
					<td>FirstName</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tr>
					<td>LastName</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tr>
					<td>Email</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tbody>
			</table>
		</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>VendorDetail</td>
		<td>
			<table>
				<caption>Vendor Detail</caption>
				<thead>
				<tr>
					<th>Property</th>
					<th>Value</th>
					<th>Min</th>
					<th>Max</th>
				</tr>
				</thead>
				<tbody>
				<tr>
					<td>FirstName</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tr>
					<td>LastName</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tr>
					<td>Email</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tr>
					<td>PhoneNumber</td>
					<td>string</td>
					<td>1</td>
					<td>1</td>
				</tr>
				<tbody>
			</table>
		</td>
		<td>1</td>
		<td>1&nbsp;</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>OrderTrackingNumber</td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>For a Commit request only.</td>
	</tr>
	<tbody>
</table>
</td>

## The Response

<table>
	<caption>Warranty Response</caption>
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
		<td>Header</td>
		<td>Response Header</td>
		<td>1</td>
		<td>1</td>
		<td>&nbsp;</td>
	</tr>
	<tr>
		<td>Body</td>
		<td>Response Body</td>
		<td>0</td>
		<td>1</td>
		<td>Has value unless there are WarrantyResponseErrors in header</td>
	</tr>
	</tbody>
</table>

<table>
	<caption>Response Header</caption>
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
		<td>RequestId</td>
		<td>UUID</td>
		<td>1</td>
		<td>1</td>
		<td>Same as request</td>
	</tr>
	<tr>
		<td>ResponseId</td>
		<td>UUID</td>
		<td>1</td>
		<td>1</td>
		<td>Manufacturer generated UUID</td>
	</tr>
	<tr>
		<td>RequestType<br></td>
		<td>Verify<br>Commit</td>
		<td>1</td>
		<td>1</td>
		<td>Same as request</td>
	</tr>
	<tr>
		<td>Action<br></td>
		<td>Cancel</td>
		<td>0</td>
		<td>1</td>
		<td>Same as request</td>
	</tr>
	<tr>
		<td>WarrantyCaseId</td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
		<td>In the response of a Create request, manufacturer generates the WarrantyCaseID.<br>In other requests, it is same as request.</td>
	</tr>
	<tr>
		<td>WarrantyResponseErrors</td>
		<td>
			<table>
				<caption>Warranty Response Errors</caption>
				<thead>
				<tr>
					<th>Property</th>
					<th>Value</th>
				</tr>
				</thead>
				<tbody>
				<tr>
					<td>Type</td>
					<td>ServiceNotAvailable<br>InvalidRequest<br>InternalError</td>
				</tr>
				<tr>
					<td>Message</td>
					<td>string</td>
				</tr>
				</tbody>
			</table>
		</td>
		<td>0</td>
		<td>N</td>
		<td>The request failed with a description of the reason.</td>
	</tr>
	<tbody>
</table>

<table>
	<caption>Response Body</caption>
	<thead>
	<tr>
		<th>Property</th>
		<th>Value</th>
		<th>Min</th>
		<th>Max</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>CaseStatus</td>
		<td>WaitingForClaim<br>Claimed<br>Certified<br>Committed<br>Completed<br>Cancelled</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tr>
		<td>ConformanceIndicator(*)</td>
		<td>YES<br>NO</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tr>
		<td>OrderReports</td>
		<td>Order Report</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tbody>
</table>

<table>
	<caption>Order Report</caption>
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
		<td>OrderId</td>
		<td>string</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tr>
		<td>ConformanceIndicator</td>
		<td>YES<br>NO</td>
		<td>1</td>
		<td>1</td>
		<td>(*)</td>
	</tr>
	<tr>
		<td>WarrantyEstimatedAmount</td>
		<td>number</td>
		<td>0</td>
		<td>1</td>
		<td>An estimation of the warranty amount.</td>
	</tr>
	<tr>
		<td>WarrantyAmount</td>
		<td>number</td>
		<td>0</td>
		<td>1</td>
		<td>When ConformanceIndicator is YES and WarrantyAmount is not empty, this will be a potential final quote.</td>
	</tr>
	<tr>
		<td>ConformanceMessages</td>
		<td>
			<table>
				<caption>Conformance Message</caption>
				<thead>
				<tr>
					<th>Property</th>
					<th>Value</th>
				</tr>
				</thead>
				<tbody>
				<tr>
					<td>Level</td>
					<td>Information<br>Warning<br>Error</td>
				</tr>
				<tr>
					<td>Message</td>
					<td>string</td>
				</tr>
				</tbody>
			</table>
		</td>
		<td>0</td>
		<td>N</td>
		<td>When ConformanceIndicator is NO, there will be ConformanceMessages with Level:Error.<br>There can ConformanceMessages with Level:Information or Level:Warning, in all request types.<br>(*)</td>
	</tr>
	<tr>
		<td>WarrantyProof</td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Has value in the response of a Commit request.<br>Seller has to include this warranty proof in the transaction documents.</td>
	</tr>
	</tbody>
</table>

(*) **ConformanceIndicator and CaseStatus always refers to the WarrantyCase, never refers to the latest request.**

## Exceptions

There could be Exceptions that happen, e.g. network error, 500 internal server error, 400 Bad request, and other unexpected exceptions.\
We treat network error and unexpected exceptions(in the call to manufacturer's warranty service) the same way.

<details>
  <summary>Not to be confused with Conformance:NO</summary>

The body of response with Conformance:NO, indicates that the warranty case has not meet conformance requirements, and the transaction is not ready to take place.\
The request was successful, in the sense that manufacturer's warranty service processed the request.
</details>

<details>
  <summary>Not to be confused with Warranty Response Errors</summary>

The request is responded, but the response header has Warranty Response Errors, indicating that an error with known cause has occurred, and the request failed.\
These errors could have special strategies for error reporting and retry/recover, contrarily we treat network error and unknown error differently.
</details>