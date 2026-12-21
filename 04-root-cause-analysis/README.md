# Inspect device administrator settings

[← Project overview](../README.md)

## Objective

Find the configuration that is consistent with the missing Windows administrator entitlement.

## Procedure and observations

### Actions

In my own Entra admin center, I opened **Devices → Device settings** and reviewed the local administrator settings.

| Setting | Observed value |
| --- | --- |
| Global Administrator role added as local administrator during join | No |
| Registering user added as local administrator during join | None |
| Additional device administrator assignments | None listed |

I followed the link for managing additional local administrators. No assignments were listed before the change.

These observations were consistent with the missing effective administrator entitlement. The screenshots do not prove every historical detail of the original device join. Changing a join-time setting alone would not automatically fix an already joined machine.

## Screenshot evidence

![Local administrator settings during Entra join](../screenshots/08-join-local-admin-settings.png)

*Evidence 08: Local administrator settings during Entra join.*

![No additional device administrator assignments](../screenshots/09-role-before.png)

*Evidence 09: No additional device administrator assignments.*

## Result

The cloud settings and empty additional-role assignment list supported the authorization diagnosis.

## Lesson learned

Distinguish join-time policy from existing device permissions.

[Return to project overview](../README.md)
