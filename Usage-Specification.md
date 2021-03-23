state transition diagram

(query vs command(Get vs Verify), having side effect or not, different symbol)

## Http endpoints

### Verify
```
POST /warranty-case
```
#### Request

<table>
	<caption>VerifyWarrantyCaseRequest<br></caption>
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
		<td>Create<br>Verify<br>Commit<br>Cancel<br></td>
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

#### Response

<table>
	<caption>VerifyWarrantyCaseRequest<br></caption>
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
		<td>WarrantyCaseResponse</td>
		<td>0</td>
		<td>1</td>
		<td>Can have value even if <code>IsSuccess=false</code></td>
	</tr>
	<tr>
		<td>FailureType</td>
		<td><a href="#Failure-Type">Failure Type</td>
		<td>0</td>
		<td>1</td>
		<td>Has value when <code>IsSuccess=false</code></td>
	</tr>
	<tr>
		<td>FailureMessage<br></td>
		<td>string</td>
		<td>0</td>
		<td>1</td>
		<td>Has value when there is a Failure type</td>
	</tr>
	<tbody>
</table>

### Get current warranty case verification
```
GET /warranty-case?orderId={orderId}
```
#### Response

### Get warranty proof
```
GET /warranty-case/warranty-proof?orderId={orderId}
```
#### Response

### Common

#### Failure type
<table >
	<thead>
	<tr>
		<th>Failure Type</th>
		<th>Remark</th>
	</tr>
	</thead>
	<tbody>
	<tr><td>RequestValidationFailure</td></tr>
	<tr><td>RequestConversionFailure</td></tr>
	<tr><td>GetWarrantyCaseVerificationFailure</td></tr>
	<tr><td>SaveExternalPartyRequestFailure</td></tr>
	<tr><td>GetExternalPartyRequestFailure</td></tr>
	<tr><td>SaveExternalPartyResponseFailure</td></tr>
	<tr><td>GetExternalPartyResponseFailure</td></tr>
	<tr><td>SaveWarrantyProofFailure</td></tr>
	<tr><td>GetWarrantyProofFailure</td></tr>
	<tr><td>ResponseValidationFailure</td></tr>
	<tr><td>ResponseConversionFailure</td></tr>
	<tr><td>SaveWarrantyCaseVerificationFailure</td></tr>
	<tr><td>SuccessfulConditionFailure</td></tr>
	<tr><td>VerifyBeforeCommitFailure</td></tr>
	<tr><td>NetworkFailure</td></tr>
	<tr><td>ServiceNotAvailableFailure</td></tr>
	<tr><td>InvalidRequestFailure</td></tr>
	<tr><td>WarrantyServiceInternalErrorFailure</td></tr>
	</tbody>
</table>
