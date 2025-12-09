<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Active Directory Account Management</h1>
This repository demonstrates various use cases and examples for managing user accounts in Active Directory (AD). It provides step-by-step instructions on common tasks, such as account lockouts, password resets, account enabling/disabling, and log observations.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2 Gen 2)

<h2>Use Cases</h2>

- Account Lockouts
  - How to configure account lockout policies via Group Policy.
  - Simulating account lockouts by attempting multiple failed login attempts.
  - Unlocking a locked account and resetting the password.

- Enabling and Disabling Accounts
  - Disabling and enabling a user account within Active Directory.
  - Observing the behavior and error messages when attempting to log in with a disabled account.

- Log Observations
  - How to observe and analyze security logs from both the Domain Controller and client machine.
  - Identifying failed login attempts, account lockouts, and other relevant events in the logs.

<h2>Instructions</h2>

**1. Getting Started**

- Log in to the Domain Controller (dc-1) using an administrator account.
- Ensure you have a user account created in Active Directory for testing purposes.

**2. Configuring Account Lockout Policies**

- Open the Group Policy Management Console (GPMC) and configure the Account Lockout Policy to lock the account after 5 failed login attempts.
- Test by attempting 6 failed logins with a bad password.

<img width="896" height="436" alt="image" src="https://github.com/user-attachments/assets/576f58b5-2220-42f1-a48b-2b46a079999c" />
<img width="790" height="332" alt="image" src="https://github.com/user-attachments/assets/1df6576d-853c-4293-a490-8cba99679084" />
<img width="1582" height="710" alt="image" src="https://github.com/user-attachments/assets/73f93478-8e28-4117-a7e7-f2c111f0d4e0" />
<img width="1718" height="1286" alt="image" src="https://github.com/user-attachments/assets/25ce8a30-502e-476e-8ac4-dd16736fbecd" />
<img width="872" height="776" alt="image" src="https://github.com/user-attachments/assets/6f1842bf-c5b6-4f16-8aa9-3b5fb44e5015" />


**3. Account Lockout Behavior** 

- Observe that the account locks after the 5th failed attempt.
- Unlock the account and reset the password for testing.

<img width="1054" height="566" alt="image" src="https://github.com/user-attachments/assets/5c0a00cd-1dce-4f0a-bd3c-aa1e3d4c70de" />
<img width="838" height="514" alt="image" src="https://github.com/user-attachments/assets/0c14f071-8078-4c8f-82ef-80e823cdc8ea" />
<img width="1862" height="1168" alt="image" src="https://github.com/user-attachments/assets/fb5bc198-8e72-4442-896c-1d75147de03e" />
<img width="834" height="1110" alt="image" src="https://github.com/user-attachments/assets/6212aeca-a666-44df-bce7-eea84039879e" />
<img width="850" height="870" alt="image" src="https://github.com/user-attachments/assets/74a9eb2d-d3a2-498d-adc6-c9ee5dfa69e8" />
<img width="774" height="524" alt="image" src="https://github.com/user-attachments/assets/10614e20-5067-44b3-8acc-9d3f9c55ac87" />
<img width="1000" height="588" alt="image" src="https://github.com/user-attachments/assets/d9beafd2-fd21-4a83-8f68-83324ceead69" />


**4. Enabling and Disabling Accounts**

- Disable a user account in Active Directory.
- Attempt to log in with the disabled account and observe the error message.
- Re-enable the account and attempt to log in again.

<img width="1006" height="546" alt="image" src="https://github.com/user-attachments/assets/501d85cd-cd34-4e5a-a7c8-9bd2ffe834a3" />
<img width="784" height="620" alt="image" src="https://github.com/user-attachments/assets/959d127b-b3af-46fb-b5ec-01ce795e7687" />
<img width="1086" height="516" alt="image" src="https://github.com/user-attachments/assets/5a6c604c-9fc2-47c7-bcf8-ebb00855f9e4" />


**5. Observing Logs**

- View the security logs on the Domain Controller to see the details of login attempts and account lockouts.
- Check the client machine’s event logs for any relevant information regarding login failures.

<img width="864" height="354" alt="image" src="https://github.com/user-attachments/assets/6f11190f-bd7e-4e46-8b0a-fff4de62df14" />
<img width="2804" height="1028" alt="image" src="https://github.com/user-attachments/assets/0ce92eab-5dfc-49cf-a0d2-b0f0c5d2c976" />


<h2>Purpose</h2>
The purpose of this repository is to provide hands-on examples and insights into managing Active Directory accounts. It highlights practical scenarios that demonstrate how to configure policies, manage account states, and troubleshoot login issues using various tools and technologies. This repository is designed to help IT professionals and system administrators gain a deeper understanding of Active Directory management.
