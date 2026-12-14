## Title

Default Credentials Lead to Administrative Access on Publicly Accessible Bonita BPM Console.

## Affected URL

https://118.69.217.153/bonita/apps/appDirectoryBonita/home/?_l=en

## Description

A publicly accessible Bonita Business Process Management (BPM) application was found to be using default administrative credentials (`install` / `install`). Successful authentication grants super administrator privileges within the Bonita Super Administrator Application dashboard, allowing full control over platform maintenance, tenant organizations, business data models (BDM), resources, applications, and license configurations.

After authentication, the account was confirmed to have elevated administrative permissions (`Super administrator`). Critical operational controls—including maintenance mode toggles, organization user management, and application deployments—were fully accessible.

This exposure creates a severe security risk, as Bonita BPM coordinates enterprise workflows, business logic, and automated operational tasks. Unauthorized super administrative access allows attackers to alter business workflows, manipulate underlying organizational data, pause running processes, or potentially access sensitive business data models.

## Steps to Reproduce

1. Navigate to the affected URL: https://118.69.217.153/bonita/apps/appDirectoryBonita/home/?_l=en`
2. Access the Bonita application login page.
3. Authenticate using default credentials (`install` / `install`).
4. Observe that authentication is successful and grants administrative access.
5. Navigate through the Super Administrator dashboard (Platform maintenance, Organization, BDM, Resources) to confirm elevated privileges.

## POC
<img width="1732" height="960" alt="image" src="https://github.com/user-attachments/assets/670fec76-b377-468a-ad82-e88c18189747" />

<img width="1782" height="967" alt="image" src="https://github.com/user-attachments/assets/27fcf5fa-a77a-493a-a314-10ecfad58031" />




## Impact

1. Unauthorized access to the Bonita Super Administrator management dashboard.
2. Capability to modify platform runtime settings, toggle maintenance modes, or pause running business processes.
3. Access to administrative organization settings, user roles, groups, and permissions.
4. Risk of unauthorized deployment or modification of Business Data Models (BDM) and platform resources.
5. Potential exposure of sensitive enterprise data managed within business workflows.

## Remediation

1. Immediately change the default credentials for the `install` account and all default administrative users within the Bonita platform.
2. Enforce strong password complexity policies for all administrator and platform user accounts.
3. Restrict access to the Bonita administration console to authorized internal users via VPN, IP allowlists, or network firewalls.
4. Disable default accounts or provisioning profiles if they are not required for active operations.
5. Regularly audit administrative logins and active user accounts for anomalous activity.
