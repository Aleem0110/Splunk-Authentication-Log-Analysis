# Windows Security Monitoring with Splunk

I built a Splunk dashboard to monitor authentication on a Windows Server 2022 domain controller. To test it, I deliberately entered an incorrect password during an unlock attempt and looked for the failure in the Windows Security log.

[Investigation notes](Documentation/Failed-Logon-Review.md) · [Dashboard SPL](SPL-Queries/03-Dashboard.md) · [Lab setup](Documentation/Lab-Setup.md)

![Splunk dashboard showing 420 security events, 135 successful logons, one reporting host and two failed logons](Screenshots/05-Security-Monitoring-Dashboard.png)

**60-minute snapshot** · The server reported 420 security events. Of those, 135 recorded successful logons and two recorded failures. Windows also logs background activity, so the successful logon count does not measure unique users.

## Investigating the two failures

```spl
index=windows_security EventCode=4625
```

![Search results for Windows Event 4625 showing two failed logon records](Screenshots/04-Failed-Login-Investigation.png)

I checked the event time and reporting host against the test, then reviewed the target account, logon type, failure reason and available source details. I also searched for successful logons (4624) around the same time.

**Finding** · The controlled failure was visible in Splunk. The screenshot shows two matches, but it does not establish that both came from the test or that a particular success followed either one. For an unexplained failure, I would compare the account and source across nearby events before deciding whether to escalate.

## Checking the event mix

![SPL statistics grouping Windows Security records by EventCode in a 15-minute search](Screenshots/03-SPL-Security-Event-Analysis.png)

This search uses a **15-minute window**. Grouping records by `EventCode` helped me see which other events the server was sending. The shorter window explains why the search total differs from the dashboard.

## How events reached Splunk

The Universal Forwarder on the domain controller sent the Security channel over a VirtualBox host-only network to Splunk Enterprise on my Windows PC. The receiver listened on TCP 9997 and stored events in `windows_security`.

<details>
<summary>View the incoming Windows Security events</summary>

![Windows Security events arriving in the windows_security index](Screenshots/02-Windows-Security-Log-Ingestion.png)

</details>

<details>
<summary>View the Splunk Enterprise home screen</summary>

![Splunk Enterprise home screen on the Windows host](Screenshots/01-Splunk-Homepage.png)

</details>

## Troubleshooting missing results

| Symptom | What I checked and changed |
|---|---|
| Events appeared in All time but disappeared from recent searches | I compared event time with index time, corrected the server clock and checked fresh events. |
| Events arrived but filtering by `EventCode` returned no matches | I checked the raw XML, switched the forwarder back to text output and verified that Splunk extracted `EventCode` again. |

## Project files

| Explore the lab | What to look for |
|---|---|
| [Setup and validation](Documentation/Lab-Setup.md) | Network separation, receiver and input settings |
| [Configuration examples](Configurations) | Security channel and receiver destination |
| [Collection checks](SPL-Queries/01-Collection.md) | Reporting host, source format and event distribution |
| [Authentication searches](SPL-Queries/02-Authentication.md) | Windows events 4624 and 4625 |
| [Troubleshooting record](Documentation/Troubleshooting.md) | Firewall, clock skew and field extraction |

**Scope** — A single-source home lab using Splunk Enterprise and manual investigation. The dashboard measures activity within the selected time window.
