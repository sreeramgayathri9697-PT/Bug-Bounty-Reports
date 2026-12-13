## Default Login Vulnerability in grafana

## OWASP Top 10
A07:2025 – Authentication Failures

## Description 

During security research, I used FOFA to identify publicly indexed instances of  exposed on the internet.

After identifying a potential application instance, I used the corresponding Nuclei template to check whether the application was vulnerable to default login credentials.

The Nuclei template identified a potential default credential issue. This could allow unauthorized users to authenticate using publicly known or unchanged default credentials, if the finding is successfully validated.

- ## Affected Endpoint:

-http://200.115.68.132/zabbix/zabbix.php
- 
- ## Steps to reproduce:
Open FOFA and search using the relevant application-specific query.

Identify an application instance within the authorized testing scope.

Review the identified host, IP address, port and application details.

Locate the relevant Nuclei YAML template from the official Nuclei templates repository.

Review the template to understand the detection logic and default credential checks.

Execute the Nuclei template against an authorized target.

Review the Nuclei output and identify whether a potential default login vulnerability is detected.

Validate the finding only within the authorized testing environment.

## Proof of Concept (PoC)

### Screenshot 1: Sign-Up Page

<img width="1797" height="705" alt="image" src="https://github.com/user-attachments/assets/a3decf47-6470-4378-9801-17239591b1d8" />

### Screenshot 2: Accessing sensitive data 

<img width="1815" height="957" alt="image" src="https://github.com/user-attachments/assets/64917fc0-c8fd-4584-a58b-ed963f7eff85" />


### Impact

Unauthorized users may gain access to applications using unchanged default credentials.

Sensitive application information may be exposed.

Administrative functionality could potentially be accessed.

Attackers may perform unauthorized actions depending on the privileges associated with the compromised account.
