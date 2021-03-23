state transition diagram

(query vs command(Get vs Verify), having side effect or not, different symbol)

## Http endpoints

### Verify
```
POST /warranty-case
```
#### Request


<table class="demo">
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
