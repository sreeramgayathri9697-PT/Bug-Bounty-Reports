## Title

Default Credentials Lead to Administrative Access on Publicly Accessible Apache ActiveMQ Console.

## Affected URL

http://35.198.236.139:8161/console/login

## Description

A publicly accessible Apache ActiveMQ Artemis management console was found to be using default administrative credentials (`artemis` / `artemis`). Successful authentication grants administrative privileges within the ActiveMQ Artemis console, allowing full access to Java Management Extensions (JMX) beans, system runtime information, message queues, topics, and broker configurations.

After authentication, the account was confirmed to have administrative privileges (`admin` role). Management functionality such as broker monitoring, configuration inspection, and runtime operations were fully accessible.

This exposure creates a significant security risk, as message brokers handle sensitive application messages, background job queues, and inter-service communication. Unauthorized administrative access can be leveraged to inspect queued messages, tamper with data, disrupt message processing, or gain operational insight into connected infrastructure.

## Steps to Reproduce

1. Navigate to the affected URL: http://35.198.236.139:8161/console/login
2. Open the Apache ActiveMQ Artemis console login page.
3. Authenticate using default administrative credentials (`admin` / `admin`).
4. Observe that login is successful.
5. Navigate through the console interface (JMX, Runtime) to verify administrative privileges.

## POC

Sign in  Page 
<img width="1807" height="731" alt="image" src="https://github.com/user-attachments/assets/259cfbe3-910e-4146-a4c2-ced580af4d97" />


Authenticated Administrative Console Access
<img width="1856" height="907" alt="image" src="https://github.com/user-attachments/assets/36d69d8b-23e4-4e6d-8fb7-d6d8e96f52d9" />

## Impact
1.Unauthorized access to the Apache ActiveMQ Artemis administration console.
2.Exposure of internal broker structures, JMX MBeans, runtime metrics, and system configuration parameters.
3.Potential exposure or manipulation of messages passing through queues and topics.
4.Risk of service disruption or denial of service by altering broker operations or stopping instances.
5.Potential leverage of exposed broker details for further reconnaissance and lateral movement within the network.

## Remediation

1. Immediately change default passwords for all administrative and user accounts defined in `artemis-users.properties` and associated security configuration files.
2. Enforce strong, complex passwords for all console and broker access roles.
3. Restrict access to the ActiveMQ management console using network-level controls such as firewalls, IP allowlists, or VPNs.
4. Disable the web console if remote web-based administration is not strictly required.
5. Ensure role-based access controls (RBAC) follow the principle of least privilege for console users and connected service accounts.
6. Routinely audit console logins and active administrative sessions for anomalous activity.
