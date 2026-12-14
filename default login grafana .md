## Default Login Vulnerability in grafana

## OWASP Top 10
A07:2025 – Authentication Failures

## Description 

During security research, I used FOFA to identify publicly indexed instances of  exposed on the internet.

After identifying a potential application instance, I used the corresponding Nuclei template to check whether the application was vulnerable to default login credentials.

The Nuclei template identified a potential default credential issue. This could allow unauthorized users to authenticate using publicly known or unchanged default credentials, if the finding is successfully validated.

- ## Affected Endpoint:

- https://167.86.69.48:9090/login
- 
- ## Description

A publicly accessible grafana  portal was found to be using default administrative credentials (`admin@admin.com` / `password`). Successful authentication grants administrative privileges within the Voyager admin dashboard, allowing full control over database records, user accounts, BREAD (Browse, Read, Edit, Add, Delete) operations, media managers, and system settings.

After authentication, the account was confirmed to have administrative privileges. Management functionality such as user impersonation, role management, database inspection, and content modification was fully accessible, indicating elevated privileges.

This exposure creates a significant security risk, as Voyager provides full CRUD access to the underlying application database. Unauthorized administrative access can be leveraged to view sensitive user records, inject malicious database entries, or take over the entire application backend.
## Proof of Concept (PoC)

### Screenshot 1: Sign-Up Page

<img width="1312" height="706" alt="image" src="https://github.com/user-attachments/assets/51401ce2-473f-4ac0-aa34-10c3160f1944" />



### Screenshot 2: Accessing sensitive data 

<img width="1302" height="687" alt="image" src="https://github.com/user-attachments/assets/8efcdd8e-e61c-4166-8fd1-558d8b320421" />

## Impact

1. Unauthorized access to the grafana  administration panel.
2. Exposure of sensitive application data, user accounts, emails, and database schemas.
3. Ability to perform full CRUD operations (Browse, Read, Edit, Add, Delete) on database tables via BREAD.
4. Risk of privilege escalation through user management or impersonation features.
5. Potential complete application compromise by altering database contents or injecting malicious administrative payloads.

## Remediation

1. Immediately change the default administrator email and password to strong, unique credentials.
2. Restrict public internet access to the admin panel using network controls such as VPNs, IP allowlists, or firewalls.
3. Ensure the framework and all packages are updated to the latest stable versions with security patches applied.
4. Disable default admin accounts or seeders when deploying applications to production environments.
5. Routinely audit administrative logs, user accounts, and database activities for unauthorized access or changes.

