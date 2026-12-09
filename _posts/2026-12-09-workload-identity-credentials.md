---
title: "Watching credentials added to service principals in Microsoft Entra ID"
date: 2026-12-09 09:00:00 +0100
tags: [security, entra-id, microsoft-sentinel, identity]
categories: [Threats and Attacks]
author: [erica_malafronte, secai_team]
pin: false
---

Applications in Microsoft Entra ID sign in with a secret or a certificate, and they can't be asked for MFA. If someone adds their own secret to an app that has strong permissions, they can act as that app without anyone getting a prompt. This article is about catching that moment: which audit log event to watch, two queries to alert on it, and which settings make it harder to do.

## Why one added secret is enough

An application's secret works like a password for the app. Microsoft's documentation says workload identities "can't perform multifactor authentication", and Conditional Access can only block them, and only for some apps. So whoever holds a valid secret or certificate can use every permission the app has, and the sign-in looks like the app doing its normal job.

Adding a secret doesn't need an admin role either. A member user can manage the credentials of an application they own. MITRE ATT&CK lists the technique as T1098.001, Additional Cloud Credentials.

OAuth apps are already a real target. In January 2024 Microsoft described how Midnight Blizzard got into an account without MFA in a legacy test tenant, then used a legacy test OAuth app with privileged access to grant the Exchange Online full_access_as_app role and read mailboxes through Exchange Web Services. Microsoft's post doesn't say they added a secret, but among the alerts it lists is one for that follow-up: "Increase in app API calls to EWS after a credential update".

![The path: an app owner's account adds a secret, signs in as the app without MFA and uses its permissions. AuditLogs records the added secret, AADServicePrincipalSignInLogs the sign-in](/assets/img/posts/workload-identity/attack-path.png)

## Where it shows up in the audit log

In the Entra audit log these activities sit under the category ApplicationManagement. The ones I'd watch:

- `Add service principal credentials`
- `Update application - Certificates and secrets management`
- `Add owner to application` and `Add owner to service principal`
- `Add app role assignment to service principal`
- `Consent to application`

The first two are the credential changes. For an app that comes from another tenant, look at "Add service principal credentials" first. The app registration lives in the vendor's tenant, so the service principal in your tenant is the only place a credential can be added locally.

## Two queries to start from

If the Entra audit logs go to a Log Analytics workspace or Microsoft Sentinel, they land in the AuditLogs table. We wrote these queries against the documented columns of that table and the field names Microsoft's own Sentinel rules use, but we haven't run them against a real tenant, so test them in yours before you build a rule on them.

The first one lists every credential added in the last 30 days, who added it and to what:

```kql
AuditLogs
| where TimeGenerated > ago(30d)
| where OperationName == "Add service principal credentials"
    or OperationName has "Certificates and secrets management"
| where Result =~ "success"
| extend Actor = coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName))
| extend Target = tostring(TargetResources[0].displayName), TargetType = tostring(TargetResources[0].type)
| project TimeGenerated, OperationName, Actor, Target, TargetType
| sort by TimeGenerated desc
```

Secrets get added when someone sets up an integration, or rotates one before it expires. A few people and a pipeline or two should explain the whole list, and I'd open a ticket for any line nobody can explain.

The second one is closer to an alert. It flags credential changes from someone who hasn't made one in the previous 14 days:

```kql
let excluded = dynamic([]);
let creds = AuditLogs
    | where TimeGenerated > ago(15d)
    | where OperationName == "Add service principal credentials"
        or OperationName has "Certificates and secrets management"
    | where Result =~ "success"
    | extend Actor = coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName));
let known = creds
    | where TimeGenerated < ago(1d)
    | distinct Actor;
creds
| where TimeGenerated > ago(1d)
| where Actor !in~ (known) and Actor !in~ (excluded)
| project TimeGenerated, OperationName, Actor, Target = tostring(TargetResources[0].displayName)
```

Expect some noise from new team members and from automation that rotates secrets. Put those accounts in `excluded` rather than stretching the 14 days.

If one of these fires, check what the service principal did after the change. Its sign-ins are in a separate table, AADServicePrincipalSignInLogs, so look there for the same app around the same time, especially from an IP address it hasn't used before.

## Controls that apply to workload identities

![Controls at each step: app management policy and property lock prevent the secret, the AuditLogs queries detect it, Conditional Access blocks and ID Protection flags the sign-in, owner review limits what the app can do](/assets/img/posts/workload-identity/controls.png)

Conditional Access works for workload identities, with some limits:

- It only covers single-tenant service principals registered in your tenant. Multitenant apps, Microsoft and third-party SaaS apps, and managed identities are out of scope.
- Block is the only control. You can block by location or by service principal risk.
- The policy has to target the service principal directly. A policy assigned to a group that contains a service principal isn't enforced for it.
- Creating or changing these policies needs a Workload Identities Premium license. Existing policies keep working without it.

Microsoft Entra ID Protection covers more apps than Conditional Access does. It detects risk on single-tenant, non-Microsoft SaaS and multitenant apps, with detections such as Leaked Credentials, Suspicious application and Anomalous service principal activity. Without Workload Identities Premium you still get the detections, with limited details. Managed identities aren't covered here either.

Some controls make it harder to add a credential in the first place:

- App management policies can block password secrets on applications, or cap how long secrets and certificates live. The tenant default policy is off until you turn it on, and it doesn't stop token issuance for apps that already exist, so check the secrets that are already there.
- App instance property lock stops credentials on an application's service principal from being changed. It doesn't cover secrets added to the app registration itself, and it's set by whoever owns the registration, so for a vendor's app it's the vendor's setting. For your own apps it's under App registrations > (your app) > Authentication. Since June 2026 it's enabled by default for new applications, so it's the older ones that need a look.
- Review who owns your applications, starting with the ones that hold application permissions, since every owner can add a secret.

Microsoft's own advice after Midnight Blizzard is to audit the privileges of all identities, service principals included, and to pay attention to apps with app-only permissions. For Exchange Online it names apps holding EWS.full_access_as_app or EWS.AccessAsUser.All, and says to remove them if they're no longer required.

## What this doesn't cover

Managed identities fall outside both Conditional Access and the ID Protection risk detections, so for them the audit log and an access review are what's left. None of the queries above catch an attacker who reuses a secret that already exists instead of adding a new one. That shows up mostly in the sign-in logs and in ID Protection detections like Leaked Credentials, and short secret lifetimes limit how long a stolen one stays useful.

Sources: [Microsoft Security blog, Midnight Blizzard: Guidance for responders on nation-state attack (25/01/2024)](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/), [Conditional Access for workload identities](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity), [Securing workload identities with ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/concept-workload-identity-risk), [Microsoft Entra audit log activity reference](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-audit-activities), [Default user permissions](https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions), [App instance property lock](https://learn.microsoft.com/en-us/entra/identity-platform/howto-configure-app-instance-property-locks), [Application management policy API overview](https://learn.microsoft.com/en-us/graph/api/resources/applicationauthenticationmethodpolicy), [AuditLogs table](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs), [AADServicePrincipalSignInLogs table](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadserviceprincipalsigninlogs), [Microsoft Sentinel rule NewAppOrServicePrincipalCredential](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20Entra%20ID/Analytic%20Rules/NewAppOrServicePrincipalCredential.yaml), [MITRE ATT&CK T1098.001](https://attack.mitre.org/techniques/T1098/001/).
