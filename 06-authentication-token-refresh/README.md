# Refresh authentication and inspect the new token

[← Project overview](../README.md)

## Objective

Determine whether role changes are represented in the Windows sign-in token.

## Procedure and observations

### Diagnostic command

```cmd
whoami /groups | findstr /i "Administrators"
```

After the first sign-out and sign-in, no matching group appeared. I then requested a Primary Refresh Token (PRT) refresh:

```cmd
dsregcmd /refreshprt
```

The first spelling attempt was incorrect; I corrected it. The command output said the PRT refresh was scheduled, not that the refresh had already finished. I allowed time for token renewal and signed out and signed back in again.

Microsoft explains that the normal CloudAP renewal interval can be up to four hours. The token must reflect the new entitlement before the user receives the expected local administrator privileges.

I reran the group check. The local Administrators group appeared in the normal command prompt with a deny-only attribute, consistent with a filtered token under UAC.

## Screenshot evidence

![Administrators group initially absent](../screenshots/11-first-sign-in-no-admin.png)

*Evidence 11: Administrators group initially absent.*

![PRT refresh scheduled](../screenshots/12-prt-refresh.png)

*Evidence 12: PRT refresh scheduled.*

![Administrators group visible in standard token](../screenshots/13-admin-group-after.png)

*Evidence 13: Administrators group visible in standard token.*

## Result

The group appeared after the refresh/sign-in sequence.

## Lesson learned

A deny-only group in a standard token does not prove the current process is elevated; test elevation separately.

[Return to project overview](../README.md)
