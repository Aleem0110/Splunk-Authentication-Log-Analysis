# Failed logon investigation

**23 December 2026 · Windows Server 2022 · Security log**

I tested whether a failed server unlock would appear in Splunk. I entered an incorrect password and then unlocked the server with the correct password.

## Event timeline

The [failed logon search](../SPL-Queries/02-Authentication.md) covered 14:03:56–14:18:56 in the time displayed by Splunk. The table lists the records in chronological order.

| Time | Host | Event code | Observation |
| --- | --- | ---: | --- |
| 14:09:28.669 | `Home_Server` | 4625 | First failed logon in the search window |
| 14:09:31.078 | `Home_Server` | 4625 | Second failure, 2.409 seconds later |

![Failed logons displayed newest first](../Screenshots/04-Failed-Login-Investigation.png)

## Assessment

The search confirmed that Splunk received failed logon events during the controlled test. Both records came from the same reporting server. The collapsed rows do not show the target account or source address, so the screenshot alone cannot tie both events to one attempt or establish malicious activity.

## How I reviewed the events

| Evidence | How I interpreted it |
|---|---|
| Event time and host | Narrowed the search to the test system and time window |
| Account For Which Logon Failed | Identified the target account separately from the reporting subject |
| Failure Reason, Status and Sub Status | Checked the reason Windows recorded for rejecting the attempt |
| Logon Type | Checked how the request reached Windows |
| Workstation and Source Network Address | Looked for origin information where Windows supplied it |

For an unexplained failure, I would compare the account, source and logon type with nearby 4624 records. A successful logon on the same server could belong to a different session.

The [dashboard](../README.md) uses a separate rolling 60-minute window. Matching counts across the two views do not establish that they contain the same records.
