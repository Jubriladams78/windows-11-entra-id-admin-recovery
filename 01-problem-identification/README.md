# Identify the elevation failure

[← Project overview](../README.md)

## Objective

Determine whether the installer failure is limited to one application.

## Procedure and observations

### Actions

1. Attempted to install the Google software.
2. The UAC window asked for administrator credentials. The password I tried did not authorize elevation.
3. Opened the Advanced User Accounts Control Panel through `netplwiz`; the same elevation restriction appeared.

The two prompts showed that the installer problem was not unique to the Google application. They did not prove that my Gmail password was incorrect.

## Screenshot evidence

![Google installer elevation prompt](../screenshots/01-uac-installer.png)

*Evidence 01: Google installer elevation prompt.*

![Advanced User Accounts elevation prompt](../screenshots/02-netplwiz-uac.png)

*Evidence 02: Advanced User Accounts elevation prompt.*

## Result

Two unrelated operations required administrator authorization.

## Lesson learned

Investigate permissions rather than repeatedly guessing passwords.

[Return to project overview](../README.md)
