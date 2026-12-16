## Title
Authentication bypass leads to Information Disclosure


## Description
**Affected URL:** https://airforce.pwnedbox.site/
During the security assessment of the AirForce web application, the authentication mechanism was examined to determine whether unauthorized access could be obtained through HTTP response manipulation.

The application presented a username and password login interface. During testing, an authentication request was submitted using invalid credentials, and the corresponding HTTP response was intercepted and examined using Burp Suite.

The original response returned an HTTP `401 Unauthorized` status code with the following JSON body:

```json
{
  "errors": [
    {
      "code": "UNAUTHORIZED",
      "message": "UnAuthorize"
    }
  ]
}
```

During the assessment, the response was modified to return an HTTP `200 OK` status code and a JSON body indicating successful authorization:

```json
{
  "success": [
    {
      "code": "AUTHORIZED",
      "message": "Authorize"
    }
  ]
}
```

After the modified response was forwarded, the application permitted access to information related to projects and other application data that was otherwise associated with the authenticated interface.

This behavior indicates that the application's client-side authentication flow may rely on the HTTP status code and response body to determine whether a user is authorized. If the backend does not independently enforce authentication and authorization on protected resources, this weakness could allow unauthorized users to access sensitive application information.

The observed exposure of project-related information raises concerns regarding the confidentiality of data accessible through the application.

## Steps to Reproduce
1. **Access the application:** Navigate to [https://airforce.pwnedbox.site/](https://airforce.pwnedbox.site/).

2. **Examine the login interface:** Observe that the application requires a username and password for authentication.

3. **Submit invalid credentials:** Enter invalid login credentials and submit the authentication request.

4. **Intercept the response:** Use Burp Suite to capture and inspect the corresponding HTTP response.

5. **Observe the original response:** Confirm that the server returns an HTTP `401 Unauthorized` status code with an error response indicating that authorization has failed.

6. **Manipulate the response:** In the authorized lab environment, modify the response status code from `401 Unauthorized` to `200 OK` and replace the error JSON body with the following success-indicating response:

   ```json
   {
     "success": [
       {
         "code": "AUTHORIZED",
         "message": "Authorize"
       }
     ]
   }
   ```

7. **Forward the modified response:** Forward the modified response and observe the application's behavior.

8. **Verify information disclosure:** Examine the resulting application interface and identify the project-related information and other data displayed after the modified response is processed.

9. **Validate backend access controls:** Where authorized, verify whether the corresponding project-data endpoints return sensitive information without a valid authenticated session.

10. **Capture evidence:** Save screenshots of the original login failure, the original and modified HTTP responses, and the project-related information accessible after manipulation.

## POC (Proof of Concept)
Include the following screenshots as evidence:

- **Screenshot 1:** AirForce application login page showing the username and password fields.
- <img width="977" height="807" alt="image" src="https://github.com/user-attachments/assets/1ad27233-f05b-4466-9680-b7ff538ed778" />
- **Screenshot 2:** Burp Suite showing the original HTTP `401 Unauthorized` response and the JSON error body.
- <img width="907" height="561" alt="image" src="https://github.com/user-attachments/assets/f112f5bf-0484-4013-aa10-fba4a0d3cf05" />
- **Screenshot 3:** Modified HTTP `200 OK` response containing the `AUTHORIZED` success indicator.
- <img width="920" height="595" alt="image" src="https://github.com/user-attachments/assets/27a7c965-015f-4bdb-ae86-738842b8f589" />

- **Screenshot 4:** Application interface displayed after the modified response is forwarded.

- <img width="977" height="857" alt="image" src="https://github.com/user-attachments/assets/1ddfe6bc-8c99-4bf8-92c1-25d365c0f48e" />





## Impact
If the backend does not independently enforce authentication and authorization, the vulnerability could result in the following impacts:

1. **Authentication bypass:** Unauthorized users may gain access to application functionality intended for authenticated users.
2. **Sensitive information disclosure:** Project-related information and other protected application data may become accessible to unauthorized parties.
3. **Exposure of confidential project details:** Depending on the data available, unauthorized access could reveal project descriptions, internal records, operational information, or other confidential details.
4. **Unauthorized access to protected resources:** If backend access controls are insufficient, an attacker may retrieve information directly from protected endpoints without valid credentials.
5. **Confidentiality compromise:** Exposure of internal project data may affect the confidentiality of organizational information.
6. **Potential follow-on attacks:** Disclosed information could assist further attacks by revealing internal workflows, project details, or other information useful for reconnaissance.
7. **Business and reputational impact:** Unauthorized disclosure of confidential project information may affect operational security and organizational trust.

The actual severity depends on the sensitivity of the exposed information, the scope of accessible resources, and whether the backend independently validates authentication and authorization.

## Remediation
1. **Enforce server-side authentication:** Validate usernames and passwords on the server and establish authenticated sessions only after successful credential verification.
2. **Do not trust client-visible responses:** HTTP status codes and JSON response fields must not be treated as substitutes for server-side authentication.
3. **Enforce authorization on every protected endpoint:** Require a valid authenticated session and appropriate permissions for all project-related resources and sensitive operations.
4. **Protect sensitive project information:** Restrict access to confidential data according to user roles and the principle of least privilege.
5. **Implement secure session management:** Use securely generated session identifiers, appropriate session expiration, and proper invalidation of unauthenticated or expired sessions.
6. **Return appropriate authentication errors:** Ensure failed authentication attempts produce consistent error responses and do not grant access to protected resources.
7. **Review API access controls:** Test project-data endpoints independently to confirm that they reject unauthenticated requests, regardless of client-side response manipulation.
8. **Monitor authentication activity:** Log failed authentication attempts and suspicious requests to protected endpoints.
9. **Retest the application:** Confirm that modifying client-visible responses cannot grant access to protected application data or bypass server-side authorization checks.
