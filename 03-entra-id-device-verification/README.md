# Verify device identity and cloud role

[← Project overview](../README.md)

## Objective

Determine whether Windows is connected to cloud identity or an on-premises AD domain.

## Procedure and observations

### Command

```cmd
dsregcmd /status | findstr /i "AzureAdJoined DomainJoined WorkplaceJoined"
```

| Field | Observed value |
| --- | --- |
| AzureAdJoined | YES |
| DomainJoined | NO |
| WorkplaceJoined | NO |

The output indicated a Microsoft Entra joined device, not a traditional AD-domain joined or merely workplace-registered device. I opened my own Microsoft Entra admin center and verified that my account held the Global Administrator role.

Global Administrator in the cloud is not, by itself, proof that an already-joined endpoint has an effective elevated Windows token.

## Screenshot evidence

![Microsoft Entra join status](../screenshots/06-entra-join-status.png)

*Evidence 06: Microsoft Entra join status.*

![Global Administrator role in the Entra portal](../screenshots/07-cloud-role.png)

*Evidence 07: Global Administrator role in the Entra portal.*

## Result

Confirmed a cloud-only Entra join and an authorized cloud administrator identity.

## Lesson learned

Use the identity system that actually manages the endpoint.

[Return to project overview](../README.md)
