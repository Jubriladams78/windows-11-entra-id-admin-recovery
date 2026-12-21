# Assign the device administrator role

[← Project overview](../README.md)

## Objective

Restore a supported administrator entitlement in my own tenant.

## Procedure and observations

### Actions taken

1. Opened **Manage Additional local administrators on all Microsoft Entra joined devices** from device settings.
2. Selected **Add assignments**.
3. Selected my authorized account for the **Microsoft Entra Joined Device Local Administrator** role.
4. Verified the assignment appeared in the list.
5. Signed out and signed in again.

The directory-wide assignment was appropriate only for this documented personal environment. Microsoft documents that the role applies across Entra joined devices, not an individual machine, and requires Entra ID P1 or P2. Production support should follow approved change controls and prefer narrowly scoped endpoint permissions where available.

**No live credentials, role membership identifiers, or tenant IDs are included here.**

## Screenshot evidence

![Device administrator role assignment confirmed](../screenshots/10-role-after.png)

*Evidence 10: Device administrator role assignment confirmed.*

## Result

The role assignment was visible in the Entra portal; its endpoint effectiveness still needed testing.

## Lesson learned

Cloud role assignment is not the same as immediate Windows session elevation.

[Return to project overview](../README.md)
