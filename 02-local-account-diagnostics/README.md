# Inspect local accounts and disk status

[← Project overview](../README.md)

## Objective

Determine whether the signed-in user has a visible local administrator entitlement and whether the built-in account is available.

## Procedure and observations

### Commands

```cmd
net localgroup administrators
net user Administrator
```

- The first command lists the local Administrators group. The only listed member was the built-in Administrator account.
- The second command reports information about that built-in account. `Account active: No` showed that the account was disabled.
- I also opened Control Panel → BitLocker Drive Encryption. The OS drive displayed `BitLocker off`. This checked recovery context; encryption was not the cause of the failure and was not changed.

I did not enable the built-in account or attempt to bypass UAC.

## Screenshot evidence

![Local Administrators group listing](../screenshots/03-local-admin-group.png)

*Evidence 03: Local Administrators group listing.*

![Built-in Administrator account is inactive](../screenshots/04-built-in-admin-disabled.png)

*Evidence 04: Built-in Administrator account is inactive.*

![BitLocker status on the OS drive](../screenshots/05-bitlocker-status.png)

*Evidence 05: BitLocker status on the OS drive.*

## Result

No explicit entry for my account was shown; the built-in Administrator was disabled.

## Lesson learned

Local group listings alone are not a complete picture of cloud role-based access.

[Return to project overview](../README.md)
