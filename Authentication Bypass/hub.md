## Title
JSON Response Manipulation Leads to Admin Authentication Bypass


## Description
**Affected URL:** https://hub.pwnedbox.site/
During the security assessment of the ControlHub Enterprise Management application, the administrator login functionality was tested for authentication bypass through HTTP response manipulation.

The application was tested using the username admin and an incorrect password. The authentication request was intercepted using Burp Suite Proxy, and the server's JSON response was examined.

The server returned an HTTP 200 OK response with the following JSON body:

{
  "status": "0",
  "user_type": ""
}
The response indicated an unsuccessful authentication attempt. During testing, the JSON response was manipulated to change the authentication status from "0" to "1" and the user_type value to "admin".

After forwarding the manipulated response, the application granted access to the Enterprise Management Console and displayed an administrator session. The interface showed administrative dashboard information, including user management records, server status information, and system statistics.

This behavior demonstrates that the client-side application can be induced to display and enter an administrative state by manipulating the authentication response. It raises a critical concern that authentication decisions may rely on client-controlled response data rather than being adequately enforced by the server.

Further validation of server-side session creation and authorization is necessary to determine whether the bypass also grants access to protected backend operations.

## Steps to Reproduce
1. **Access the login page:** Navigate to [https://hub.pwnedbox.site/](https://hub.pwnedbox.site/) and open the ControlHub administrator login interface.

2. **Submit incorrect credentials:** Enter the username `admin` and an incorrect password, then click **Sign In**.

3. **Intercept the authentication response:** Use Burp Suite Proxy to intercept the login transaction and inspect the response returned by the server.

4. **Observe the original JSON response:** The server returns an HTTP `200 OK` response with the following body:

   ```json
   {
     "status": "0",
     "user_type": ""
   }
   ```

5. **Manipulate the JSON response:** In the authorized lab environment, modify the response values to indicate successful authentication and an administrator user type:

   ```json
   {
     "status": "1",
     "user_type": "admin"
   }
   ```

6. **Forward the modified response:** Forward the manipulated response to the client and observe how the application handles the authentication result.

7. **Verify the resulting application state:** Observe that the application displays the Enterprise Management Console with an administrator session and dashboard information.

8. **Assess the security impact:** Verify whether protected administrative actions and backend endpoints are accessible, and whether the server independently enforces authentication and authorization.

## POC (Proof of Concept)
- **Screenshot 1:** ControlHub administrator login page displaying an authentication failure after incorrect credentials are submitted.
- <img width="955" height="752" alt="image" src="https://github.com/user-attachments/assets/253dc43c-014d-48de-aff6-f3b118a43f0d" />

- **Screenshot 2:** Burp Suite request and original JSON response showing `"status": "0"` and an empty `user_type`.
<img width="916" height="821" alt="image" src="https://github.com/user-attachments/assets/2498b391-a7c1-41f9-b392-27fe8118cd4e" />

- **Screenshot 3:** Burp Suite response after manipulation, showing `"status": "1"` and `"user_type": "admin"`.

<img width="936" height="840" alt="image" src="https://github.com/user-attachments/assets/b3f0fc0b-0ccc-453d-b4da-7ec9192d6b9d" />

- **Screenshot 4:** Enterprise Management Console displayed after the manipulated response is forwarded, showing an administrator session and administrative dashboard information.

- <img width="955" height="797" alt="image" src="https://github.com/user-attachments/assets/07b6a638-f6c2-402a-be04-f3ce310927cb" />




## Impact
If the server does not independently enforce authentication and authorization, this vulnerability could have the following consequences:

1. **Administrative authentication bypass:** An attacker may be able to reach the administrator interface without supplying valid credentials.
2. **Unauthorized access to management functionality:** Administrative features may become accessible to unauthenticated users if backend authorization checks are missing.
3. **Exposure of sensitive information:** User records, internal server information, system statistics, or other administrative data may be exposed.
4. **Potential unauthorized modification:** If protected administrative operations are also accessible, an attacker may be able to modify user accounts or management settings.
5. **Infrastructure security risks:** Access to server management functionality could expose operational details useful for further attacks.
6. **Loss of confidentiality and integrity:** Genuine unauthorized administrative access could compromise sensitive information and the integrity of the management platform.

The severity depends on whether the server accepts unauthorized administrative requests, rather than merely allowing the client to display the dashboard.

## Remediation
1. **Enforce server-side authentication:** Verify submitted credentials on the server and reject unsuccessful authentication attempts regardless of client-side response handling.
2. **Do not trust client-controlled authentication state:** Treat JSON fields such as `status` and `user_type` as response data, not as proof of authorization.
3. **Implement secure session management:** Issue an authenticated session only after successful server-side credential validation.
4. **Enforce server-side authorization:** Check the authenticated user's permissions on every administrative endpoint and sensitive operation.
5. **Prevent privilege escalation:** Determine the user's role from trusted server-side session data rather than accepting a client-supplied role.
6. **Use appropriate failure responses:** Return consistent authentication failure responses and ensure the client cannot override the server's authorization decision.
7. **Audit administrative access:** Review authentication logs and protected endpoint activity for unexpected access.
8. **Retest the vulnerability:** Confirm that incorrect credentials are rejected and that modifying the client-visible response cannot grant access to administrative functionality or protected backend operations.
