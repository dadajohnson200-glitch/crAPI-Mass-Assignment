crAPI Lab: Exploiting Mass Assignment via Improper Input Binding (OWASP API06:2023)

Overview

During an application penetration testing lab on the crAPI (Completely Ridiculous API) platform, I identified a business logic flaw and a Mass Assignment vulnerability within the shopping component's order-processing mechanism.
The underlying problem stems from automatic data binding on the backend. The API endpoint implicitly trusts client-supplied JSON keys and maps them straight to database model structures without validating or filtering object properties. By shifting away from the browser UI and manipulating the raw HTTP requests in Burp Suite, I was able to alter data properties that should be strictly internal, resulting in an unauthorized account balance manipulation.

Technical Walkthrough & Methodology

1. Intercepting the Request

I placed a normal order for a car accessory ("Wheel") on the web frontend and captured the traffic using Burp Suite Proxy. The standard base payload targets the ⁠POST /workshop/api/shop/orders⁠ endpoint with the following structure:
{
  "product_id": 2,
  "quantity": 1
}
<img width="801" height="383" alt="response" src="https://github.com/user-attachments/assets/217da3e9-5fd2-442a-94d8-b1e3a07fac30" />

3. Parameter Tampering & Property Injection
   
I forwarded the request to Burp Suite Repeater to bypass the front-end validation rules entirely. To test how the backend handles unexpected inputs and unmapped properties, I modified the payload to include a negative integer (⁠-11⁠) for the quantity field and appended a hidden tracking parameter (⁠"status": "delivered"⁠):

{
  "product_id": 2,
  "quantity": -11,
  "status": "delivered"
}
<img width="799" height="386" alt="math mass assignment" src="https://github.com/user-attachments/assets/7fc99148-8f6c-4c13-bb54-1e2baafb148a" />

3. xploitation & Business Logic Breakdown
   
The backend application accepted the modified JSON payload without enforcing strict boundaries or property whitelisting. Because the server blindly uses incoming data for its internal transactions, it executed the standard pricing math using my negative value:
                      Price * Quantity=Totl Cost
                       10.00 * -11 = -110

Instead of throwing a validation error, the server processed this negative total as a transaction credit (a refund). The database logic subtracted this negative number from my global wallet balance:
                          New Balance=80.00-(-110.00)=190.00

The API gateway responded with a ⁠200 OK⁠, echoing back an updated credit profile. Refreshing the crAPI dashboard verified that the exploit was successful: the user wallet permanently updated to $190.00, while the past orders ledger generated an active order receipt showing a total of $-110.00<img width="851" height="344" alt="past order" src="https://github.com/user-attachments/assets/13f8b4d9-319e-4e47-91b5-50f844fa6db9" />
<img width="859" height="344" alt="available balance" src="https://github.com/user-attachments/assets/799b16f0-1d6d-460a-a3ac-34e57ed9bfbe" />

Remediation

To secure this endpoint, developers should avoid blind automatic data binding (such as passing unvalidated body parameter maps straight into database models or ORM constructors).
 Data Transfer Objects (DTOs): Implement strict DTOs or explicit allow-lists at the controller level to bind only user-permitted properties (⁠product_id⁠ and positive integer boundaries for ⁠quantity⁠).
 Input Validation: Enforce server-side checks to reject any transaction payload where ⁠quantity⁠ is less than 1.
 Property Restriction: Ensure that internal operational attributes like ⁠status⁠ or ⁠credit⁠ can never be modified via user-facing submission pipeline

