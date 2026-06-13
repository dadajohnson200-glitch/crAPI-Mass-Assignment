# crAPI Lab: Exploiting Mass Assignment via Improper Input Binding (OWASP API06:2023)

## Overview
During an application penetration testing lab on the **crAPI (Completely Ridiculous API)** platform, I identified a business logic flaw and a **Mass Assignment** vulnerability within the shopping component's order-processing mechanism. 

The underlying problem stems from automatic data binding on the backend. The API endpoint implicitly trusts client-supplied JSON keys and maps them straight to database model structures without validating object properties. By shifting away from the browser UI and manipulating the raw HTTP requests in Burp Suite, I was able to alter data properties that should be strictly internal, resulting in an unauthorized account balance manipulation.

---

## Technical Walkthrough

### 1. Intercepting the Request
I placed a normal order for a car accessory ("Wheel") on the web frontend and captured the traffic using Burp Suite Proxy. The standard base payload targets the `POST /workshop/api/shop/orders` endpoint with the following structure:

```json
{
  "product_id": 2,
  "quantity": 1
}
<img width="801" height="383" alt="response" src="https://github.com/user-attachments/assets/16e8b5ed-9158-480b-a213-5ecf190c9fd8" />

2. Parameter Tampering 
I forwarded the request to Burp Suite Repeater to bypass the front-end validation rules entirely. To test how the backend handles unexpected inputs and unmapped properties, I modified the payload to include a negative integer (⁠-11⁠) for the quantity field and appended a hidden tracking parameter (⁠"status": "delivered"⁠):
{
  "product_id": 2,
  "quantity": -11,
  "status": "delivered"
}
<img width="799" height="386" alt="math mass assignment" src="https://github.com/user-attachments/assets/95ee9cbf-45cd-45c0-af93-1677f6a13de4" />

3. Exploitation

The backend application accepted the modified JSON payload without enforcing strict boundaries. Because the server blindly uses incoming data for its internal transactions, it executed the standard pricing math using my negative value:
 Pricing Calculation: 10.00 (Price) × -11 (Quantity) = -110.00 Total Cost
 Account Balance Update: 80.00 (Old Balance) - (-110.00 Transaction Cost) = 190.00 New Balance
Instead of throwing a validation error, the server processed this negative total as a transaction credit (a refund), updating the database and permanently bumping my available shop balance from $80.00 up to $190.00.

<img width="851" height="344" alt="past order" src="https://github.com/user-attachments/assets/48af314d-d71a-4b01-bcb2-ed5d0a658893" />
<img width="859" height="344" alt="available balance" src="https://github.com/user-attachments/assets/79502f8b-89e6-48b1-9cf5-87247b32d520" />

Remediation
To secure this endpoint, developers should avoid blind automatic data binding

 Data Transfer Objects (DTOs): Implement strict DTOs allow-lists at the controller level to bind only user-permitted properties (⁠product_id⁠ and positive integer boundaries for ⁠quantity⁠).
 Input Validation: Enforce server-side checks to reject any transaction payload where ⁠quantity⁠ is less than 1.

 Property Restriction: Ensure that internal operational attributes like ⁠status⁠ or ⁠credit⁠ can never be modified via user-facing submission pipelines.


