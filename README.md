# Windows 11 administrator access recovery using Microsoft Entra ID

**Author:** Jubril Adams  
**Project type:** Personal Windows and cloud identity troubleshooting lab  
**Documented session:** December 18, 2026  
**Status:** Administrator elevation verified; original installer retest pending

## Project overview

A personally owned Windows 11 PC joined to my Microsoft Entra tenant repeatedly requested administrator credentials. Instead of resetting Windows, I diagnosed the endpoint's account configuration and cloud identity, assigned an authorized device administrator role, refreshed the authentication token, and validated elevation using Command Prompt.

This is an original case study from my own environment, not a claim of production experience for an employer or client.

| Before | After |
| --- | --- |
| UAC required administrator credentials and denied access. | Elevated Command Prompt successfully opened. |
| Administrators group absent from the initial user token. | Administrators group visible after the new sign-in. |

| Initial elevation prompt | Verified elevated Command Prompt |
| --- | --- |
| ![Initial UAC prompt](screenshots/01-uac-installer.png) | ![Elevated Command Prompt](screenshots/14-elevated-command-prompt.png) |

## Environment

| Component | Configuration |
| --- | --- |
| Endpoint | Personally owned Windows 11 PC |
| Identity | Microsoft Entra ID joined; not AD domain joined |
| Tools | Command Prompt, UAC, Entra admin center, BitLocker control panel |
| Authorization | Global Administrator in my own tenant |
| Evidence | Original photographs, cropped and redacted |

## Case-study workflow

```mermaid
flowchart TD
 A[UAC elevation blocked] --> B[Check local accounts]
 B --> C[Verify device join and cloud role]
 C --> D[Review administrator settings]
 D --> E[Assign authorized device admin role]
 E --> F[Refresh authentication and sign in]
 F --> G[Verify token group and elevated prompt]
 G --> H[Retest original installer - pending]
```

## Step-by-step documentation

| Step | Investigation | Outcome |
| --- | --- | --- |
| 01 | [Identify the elevation failure](01-problem-identification/README.md) | Two unrelated operations required administrator authorization. |
| 02 | [Inspect local accounts and disk status](02-local-account-diagnostics/README.md) | No explicit entry for my account was shown; the built-in Administrator was disabled. |
| 03 | [Verify device identity and cloud role](03-entra-id-device-verification/README.md) | Confirmed a cloud-only Entra join and an authorized cloud administrator identity. |
| 04 | [Inspect device administrator settings](04-root-cause-analysis/README.md) | The cloud settings and empty additional-role assignment list supported the authorization diagnosis. |
| 05 | [Assign the device administrator role](05-administrator-role-assignment/README.md) | The role assignment was visible in the Entra portal; its endpoint effectiveness still needed testing. |
| 06 | [Refresh authentication and inspect the new token](06-authentication-token-refresh/README.md) | The group appeared after the refresh/sign-in sequence. |
| 07 | [Verify elevated administrator access](07-solution-validation/README.md) | Administrator elevation verified. Original installation completion is still unverified. |

## Tools and skills demonstrated

- Windows endpoint diagnostics and UAC
- Entra device identity and role-based access control
- Local account and group inspection
- Authentication token troubleshooting
- Evidence-based incident verification and technical documentation

## Command reference

| Command | Purpose |
| --- | --- |
| `net localgroup administrators` | List explicit local administrator group members |
| `net user Administrator` | Check built-in account status |
| `dsregcmd /status` | Inspect device join and identity state |
| `whoami /groups` | Inspect security groups in the current token |
| `dsregcmd /refreshprt` | Request a PRT refresh; does not itself prove completion |

## Security considerations

The assigned role is tenant-wide, not limited to one PC. In a managed environment, obtain authorization, confirm licensing, use appropriately scoped roles, and document rollback and recovery before changing administrator access. UAC remained in place. Screenshot copies are redacted; never publish raw portal screenshots, recovery keys, credentials, or personal account details.

## Additional materials

- [Screenshot evidence index](screenshots/README.md)
- [Publication checklist and LinkedIn draft](docs/publishing.md)
- [Reusable project documentation template](docs/project-template.md)
- [Presentation export instructions](presentation/README.md)

## References

- [Microsoft Learn: Manage local administrators on Microsoft Entra joined devices](https://learn.microsoft.com/en-us/entra/identity/devices/assign-local-admin)
- [Microsoft Learn: Troubleshoot missing local administrator privileges](https://learn.microsoft.com/en-us/troubleshoot/entra/entra-id/dir-dmns-obj/no-local-admin-privileges-azure-ad-joined-device)
- [Microsoft Learn: How User Account Control works](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works)

## Acknowledgment

The numbered, evidence-first repository organization is inspired by [fsaragon's Active Directory IT Support Lab Series](https://github.com/fsaragon/active-directory-it-support-lab). All troubleshooting observations and screenshots in this project are from my own case study.
