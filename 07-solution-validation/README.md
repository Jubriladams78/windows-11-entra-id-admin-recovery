# Verify elevated administrator access

[← Project overview](../README.md)

## Objective

Validate the recovery by opening a process that needs administrative elevation.

## Procedure and observations

### Actions

1. Opened Start and searched for Command Prompt.
2. Chose **Run as administrator**.
3. Confirmed that the new window title displayed **Administrator: Command Prompt**.

| Verification | Result |
| --- | --- |
| Role listed in Entra portal | Confirmed |
| PRT refresh scheduled | Confirmed |
| Administrators group in user token | Confirmed |
| Elevated Command Prompt opened | Confirmed |
| Original Google installer successfully completes | Not retested in the supplied evidence |

The original Windows installation and files were retained; no reset, reinstall, or UAC bypass was used in the documented session.

### Follow-up

Retest the original installer from its trusted publisher and record the result. Review the scope of the role and retain an approved recovery path before removing any temporary rights.

## Screenshot evidence

![Elevated Command Prompt window](../screenshots/14-elevated-command-prompt.png)

*Evidence 14: Elevated Command Prompt window.*

## Result

Administrator elevation verified. Original installation completion is still unverified.

## Lesson learned

Close an incident only after the original user-facing operation is retested.

[Return to project overview](../README.md)
