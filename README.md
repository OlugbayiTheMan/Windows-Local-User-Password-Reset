# Windows Local User Password Reset and Account Management

## Project Overview

Password management is an essential responsibility of System Administrators, IT Support Analysts, and cybersecurity professionals.

This project demonstrates three methods a Windows Administrator can use to reset a local user's password without knowing the previous password. It also highlights the importance of secure account recovery, identity verification, access management, and administrative privileges.

## Project Objectives

- Manage local Windows user accounts.
- Perform administrative password resets.
- Restore user access to Windows computers.
- Utilize graphical and command-line administrative tools.
- Apply security best practices to password management.
- Understand the relationship between system administration and cybersecurity.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Windows 10/11 | Operating system |
| Computer Management | Graphical user account management |
| Command Prompt | Command-line account administration |
| PowerShell | Administrative account management and automation |
| Local Users and Groups | Local account administration |

## Practical Scenario

An employee forgets their password and is unable to access their Windows computer.

As a System Administrator, my responsibility is to verify the employee's identity, confirm authorization, reset the password securely, and restore access without compromising organizational security.

## Method 1: Resetting a Password Using Computer Management

### Implementation Steps

1. Sign in with an administrator account.
2. Press Windows + R.
3. Enter `compmgmt.msc`.
4. Navigate to Local Users and Groups.
5. Select Users.
6. Right-click the affected user account.
7. Select Set Password.
8. Review the security warning and click Proceed.
9. Enter and confirm the new password.
10. Click OK.

**Expected Result:** The user's password is successfully reset, allowing the user to authenticate with the new credentials.

Note: Local Users and Groups is not available through Computer Management on Windows Home editions.

## Method 2: Resetting a Password Using Command Prompt

Open Command Prompt with administrator privileges.

### Display all local user accounts

`net user`

This command displays the local user accounts available on the computer.

### Reset a user's password

`net user username *`

For example:

`net user John *`

Enter and confirm the new password when prompted.

The asterisk prevents the password from being displayed on the screen or included directly in the command.

### Expected Output

`The command completed successfully.`

## Method 3: Resetting a Password Using PowerShell

Open PowerShell with administrator privileges.

### Display local user accounts

`Get-LocalUser`

### Securely request a new password

`$Password = Read-Host "Enter New Password" -AsSecureString`

### Reset the user's password

`Set-LocalUser -Name "John" -Password $Password`

PowerShell provides an efficient approach to account administration and supports the automation of authorized administrative tasks.

## Testing and Verification

The following test cases can be used to validate the password reset.

| Test Case | Expected Result |
|---|---|
| Display local user accounts | Local accounts are listed |
| Reset password using GUI | Password reset succeeds |
| Reset password using CMD | Command completes successfully |
| Reset password using PowerShell | Password is updated |
| Authenticate using the old password | Access is denied |
| Authenticate using the new password | Access is granted |
| Attempt reset without administrative privileges | Access is denied |

## Cybersecurity Considerations

Although password resets are routine IT Support activities, improper account management can introduce significant security risks.

The following security practices should be observed:

- Verify the user's identity before resetting credentials.
- Follow organizational password policies.
- Apply the principle of least privilege.
- Use authorized administrator accounts.
- Avoid exposing passwords in scripts or command history.
- Communicate temporary passwords through secure channels.
- Require password changes at the next login where supported and appropriate.
- Document password reset activities.
- Review relevant security event logs.

Administrative password resets may also affect access to EFS-encrypted files, personal certificates, and previously stored credentials.

## Security Event Monitoring

Windows Event Viewer can be used to monitor password reset activities when the appropriate audit policies are enabled.

Navigate to:

Event Viewer → Windows Logs → Security

| Event ID | Description |
|---|---|
| 4724 | An attempt was made to reset an account's password |
| 4723 | An attempt was made to change an account's password |
| 4624 | An account was successfully logged on |
| 4625 | An account failed to log on |
| 4738 | A user account was changed |

Monitoring these events supports accountability, security auditing, and the investigation of suspicious account activities.

## Alignment with NIST Cybersecurity Framework 2.0

This project demonstrates practices relevant to the following NIST CSF 2.0 categories:

| Category | Application |
|---|---|
| PR.AA-01 | Management of identities and credentials |
| PR.AA-02 | Identity verification before account recovery |
| PR.AA-03 | Secure user authentication |
| PR.AA-05 | Access permissions and least privilege |
| PR.PS-04 | Generation and availability of security logs |

## Alignment with NIST SP 800-53 Rev. 5

| Control | Description |
|---|---|
| AC-2 | Account Management |
| AC-6 | Least Privilege |
| IA-5 | Authenticator Management |
| AU-2 | Event Logging |
| AU-6 | Audit Record Review, Analysis, and Reporting |

These mappings illustrate how routine Windows administration activities support broader cybersecurity governance and access management objectives. They do not independently establish compliance.

## Skills Demonstrated

- Windows System Administration
- Desktop and IT Support
- Local User Account Management
- Identity and Access Management (IAM)
- Password Management
- Command Prompt Administration
- PowerShell Administration
- Security Event Monitoring
- Access Control
- Cybersecurity Risk Awareness
- Technical Documentation

## Project Evidence

Supporting screenshots can be added to the repository to demonstrate:

- Local Users and Groups configuration.
- Password reset using Computer Management.
- Command Prompt execution.
- PowerShell execution.
- Successful user authentication.
- Windows security event logs.

## Conclusion

This project illustrates how a routine IT Support responsibility contributes to organizational security and operational continuity.

Password management is more than helping users regain access to their computers. It involves protecting user identities, enforcing access controls, maintaining accountability, and reducing security risks.

Understanding these administrative procedures provides a practical foundation for System Administration, IT Support, Identity and Access Management, and cybersecurity operations.

## References

- Microsoft Learn: https://learn.microsoft.com/
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- NIST SP 800-53 Rev. 5: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final

## Author

**Olaiya Olowooye**

System Administration | IT Support | Cybersecurity | GRC

Passionate about secure IT infrastructure, access management, cybersecurity, and continuous professional development.
