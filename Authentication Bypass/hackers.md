## Title
Email Verification code bypass in account registration process


## Description
**Affected URL:** https://hackers.pwnedbox.site/
During the security assessment of the UPchieve web application, the account registration process was examined to determine whether email verification could be bypassed through HTTP response manipulation.

The registration workflow consists of multiple steps, beginning with the selection of an account type and followed by the submission of registration details, including an email address and password. The application indicates that a verification code is sent to the registered email address as part of the account creation process.

During testing, the verification process was initiated using the registration workflow, and the relevant HTTP requests and responses were intercepted using Burp Suite. An incorrect verification code was submitted to observe how the application handled unsuccessful verification attempts.

The intercepted response was then modified to indicate successful verification by changing the relevant success indicator to `true`. After the modified response was forwarded, the application proceeded past the verification stage, indicating that the client-side registration workflow could be influenced by manipulating the verification response.

This behavior suggests that the application may rely on client-side response handling to determine whether verification has succeeded. If the server does not independently enforce email verification before creating an account or granting access, this could allow users to bypass the intended verification requirement.


## Steps to Reproduce

1. **Access the registration page:** Navigate to [https://hackers.pwnedbox.site/](https://hackers.pwnedbox.site/).

2. **Initiate account registration:** Select the appropriate registration option and proceed through the initial registration step.

3. **Enter registration details:** Provide the required email address and password, then continue to the verification stage.

4. **Intercept the verification request:** Configure Burp Suite Proxy to capture the HTTP request associated with the verification process.

5. **Submit an incorrect verification code:** Enter an invalid verification code and submit it while monitoring the corresponding HTTP response in Burp Suite.

6. **Examine the response:** Record the original response and identify the field or indicator used by the application to represent verification success or failure.

7. **Manipulate the response:** In the authorized lab environment, modify the relevant success indicator in the intercepted response to indicate success (`true`).

8. **Forward the modified response:** Forward the modified response and observe whether the application proceeds beyond the verification step despite the incorrect code.

9. **Verify the registration outcome:** Determine whether the application permits completion of account registration or grants access to authenticated functionality without successful server-side verification.

10. **Capture supporting evidence:** Save screenshots of the registration workflow, the original unsuccessful verification response, the modified response, and the resulting application state.

## POC (Proof of Concept)
The following screenshots should be included as supporting evidence:

- **Screenshot 1:** Initial registration page displaying the account-type selection.
- <img width="982" height="882" alt="image" src="https://github.com/user-attachments/assets/30bfd561-f704-49da-b19a-d4c43be523c3" />

- **Screenshot 3:** Registration details page showing the phone number.
<img width="977" height="860" alt="image" src="https://github.com/user-attachments/assets/aebb9a43-f557-4361-b914-d257cd2a8c52" />

- **Screenshot 4:** Wrong OTP entered.
<img width="982" height="907" alt="image" src="https://github.com/user-attachments/assets/e6515d59-413a-4eb7-8c98-6c138640fded" />

- - **Screenshot 5:** Modified verification response showing the success indicator changed to `true`
<img width="922" height="567" alt="image" src="https://github.com/user-attachments/assets/c96af2c9-1806-44e2-8b54-d952bd3095c7" />

- **Screenshot 6:** Application state after forwarding the modified response.
- <img width="947" height="882" alt="image" src="https://github.com/user-attachments/assets/1ea6f633-a646-4d21-9eb3-e28fbedd34b7" />



## Impact
If the application fails to enforce email verification on the server, the potential impacts include:

1. **Email verification bypass:** An attacker may be able to proceed through registration without supplying a valid verification code.
2. **Unauthorized account registration:** Accounts may be created using email addresses that the registrant has not demonstrated control over.
3. **Abuse of registration functionality:** Attackers may register accounts with unverified or fabricated email addresses, depending on the application's validation controls.
4. **Circumvention of identity verification controls:** If email verification is relied upon to establish account ownership, bypassing it weakens that security control.
5. **Potential unauthorized access:** If the application grants authenticated access before completing server-side verification, protected functionality may become accessible without satisfying the intended registration requirements.
6. **Downstream account security risks:** Other security controls that depend on verified email ownership, such as account recovery or notifications, may be undermined if they treat unverified accounts as verified.

The actual severity depends on whether the server independently validates verification codes, records verification status, and prevents unverified accounts from accessing protected functionality.

## Remediation
1. **Enforce verification server-side:** Validate the verification code on the server before marking an email address as verified.
2. **Do not trust client-side response manipulation:** The application must not treat a client-visible success indicator as authoritative proof of successful verification.
3. **Enforce registration state transitions:** Prevent account creation or activation until the required verification process has been successfully completed on the server.
4. **Bind verification codes to registration attempts:** Associate each code with the intended email address and registration session.
5. **Implement expiration and single-use controls:** Verification codes should expire after a defined period and become invalid after successful use.
6. **Apply rate limiting:** Limit repeated verification attempts and code resends to reduce brute-force and abuse risks.
7. **Validate protected functionality independently:** Ensure authenticated endpoints check account status and required verification flags on every relevant request.
8. **Retest the registration workflow:** Confirm that an incorrect code is rejected even when client-visible responses are manipulated, and that unverified accounts cannot be activated through response modification.
