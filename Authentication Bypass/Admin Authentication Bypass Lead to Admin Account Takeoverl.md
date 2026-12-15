## Title
Admin Authentication Bypass Lead to Admin Account Takeover


## Description
**Affected URL:** https://adminpanel.pwnedbox.site/
During the security assessment of the UPS Shipment Administration Portal, the administrator login functionality was tested for authentication bypass through HTTP response manipulation.

The login process was tested using the username admin and an incorrect password. The authentication request was intercepted using Burp Suite Proxy, and the server's JSON response was examined.

The server returned an HTTP 200 OK response with the following JSON body:

{
  "status": false,
  "errorMessage": "Username and Password does not match."
}
During testing, the response was manipulated by changing the status value from false to true. After the modified response was forwarded, the application displayed the administrative dashboard, including navigation options for Dashboard, Shipments, Reports, Process Return, Users, and Settings.

The dashboard also displayed shipment records, customer-related information, and administrative actions, including a Delete option for shipment records.

This behavior indicates that the application's client-side authentication flow may rely on the response body to determine whether a login attempt succeeds. The ability to reach the administrative interface after manipulating a failed-login response raises concerns about insufficient enforcement of authentication and authorization.

The extent of the vulnerability depends on whether the backend independently verifies the user's authentication state and permissions when administrative functions are accessed.

## Steps to Reproduce
1. **Access the login page:** Navigate to [https://adminpanel.pwnedbox.site/](https://adminpanel.pwnedbox.site/).

2. **Submit incorrect credentials:** Enter the username `admin` and an incorrect password, then click **Sign In**.

3. **Intercept the authentication response:** Configure Burp Suite Proxy to capture the login transaction and inspect the server's response.

4. **Observe the original response:** The server returns an HTTP `200 OK` response containing:

   ```json
   {
     "status": false,
     "errorMessage": "Username and Password does not match."
   }
   ```

5. **Manipulate the response:** In the authorized lab environment, change the `status` value from `false` to `true` in the intercepted response.

6. **Forward the modified response:** Forward the response to the application and observe how the client handles the modified authentication result.

7. **Verify dashboard access:** Observe that the UPS Shipment Administration Portal displays the administrative dashboard and its associated navigation options.

8. **Assess the impact:** Determine whether administrative functions, such as viewing shipment records, accessing customer information, managing users, or performing shipment-related actions, are also accepted by the backend without valid authentication.

9. **Capture evidence:** Save screenshots of the original failed-login response, the modified response, and the resulting administrative dashboard.

## POC (Proof of Concept)
- **Screenshot 1:** UPS Shipment Administration Portal login page

- <img width="980" height="792" alt="image" src="https://github.com/user-attachments/assets/58d10179-6147-41b3-afcf-87f2a0967431" />

- **Screenshot 2:** Burp Suite showing the login request and original JSON response with `"status": false`.
-
<img width="920" height="776" alt="image" src="https://github.com/user-attachments/assets/51a95c25-320f-4438-8f29-1cddbad3e43d" />

- **Screenshot 3:** Burp Suite showing the modified JSON response with `"status": true`.

- <img width="932" height="806" alt="image" src="https://github.com/user-attachments/assets/88f519ff-7ce2-4544-a92f-dbd16ec53436" />

- **Screenshot 4:** Administrative dashboard displayed after the modified response is forwarded, showing shipment reports, customer-related records, and administrative navigation options.
<img width="980" height="886" alt="image" src="https://github.com/user-attachments/assets/db36638a-5289-4865-bf15-af9bf85988ff" />

- 




## Impact
If the backend does not independently enforce authentication and authorization, this vulnerability could result in:

1. **Administrative authentication bypass:** An attacker may be able to reach the administrative interface without valid credentials.
2. **Exposure of shipment information:** Shipment tracking records, pickup and return locations, service details, and processing statuses may be accessible without authorization.
3. **Potential exposure of personally identifiable information (PII):** Customer-related information displayed by the application could be exposed to unauthorized users, depending on the actual records and accessible functionality.
4. **Unauthorized shipment management:** If backend authorization checks are absent, an attacker may be able to modify or delete shipment records.
5. **Unauthorized user administration:** Access to user-management functionality could enable account changes or privilege abuse if the corresponding operations are insufficiently protected.
6. **Operational disruption:** Unauthorized changes to shipment or return records could affect shipment processing and business operations.
7. **Confidentiality and integrity compromise:** Genuine unauthorized access to protected administrative operations could expose sensitive information and allow unauthorized changes to business data.

The overall severity depends on whether the server accepts protected operations without a valid authenticated session. Dashboard visibility alone does not establish that backend authorization has been bypassed.

## Remediation

1. **Enforce authentication server-side:** Validate credentials on the server and reject unsuccessful login attempts independently of client-side response handling.
2. **Do not trust client-controlled response values:** A client-visible `status` field must not serve as the sole basis for granting administrative access.
3. **Implement secure session management:** Create an authenticated session only after successful credential verification.
4. **Enforce authorization on every protected endpoint:** Require valid authentication and appropriate permissions for shipment, report, user, and settings operations.
5. **Protect sensitive customer data:** Apply least-privilege access controls and restrict exposure of customer-related information to authorized personnel.
6. **Secure administrative actions:** Require server-side authorization checks for destructive operations, including shipment deletion and user-management changes.
7. **Log and monitor authentication events:** Record failed logins, administrative access, and sensitive changes to help detect suspicious activity.
8. **Retest the application:** Confirm that incorrect credentials are rejected and that manipulating the client-visible response cannot grant access to the dashboard or protected backend functionality.
