# Windows Authentication Monitoring with Splunk

I configured a Splunk Universal Forwarder on a Windows Server 2022 domain controller, built a four-panel dashboard in Splunk Enterprise, and tested whether I could trace a failed server unlock through the Windows Security log.

[Lab architecture](Documentation/Lab-Setup.md) · [Investigation report](Documentation/Failed-Logon-Review.md) · [Dashboard queries](SPL-Queries/03-Dashboard.md) · [Troubleshooting](Documentation/Troubleshooting.md)

## Security dashboard

![Windows Security Monitoring dashboard with 420 events, 135 successful logons, 2 failed logons and 1 reporting host](Screenshots/05-Security-Monitoring-Dashboard.png)

In a **60-minute window**, one server reported **420 Security events**. Of those, 135 were successful logons (4624) and two were failed logons (4625). These counts measure events, so multiple logons can belong to the same user or service.

## Failed logon investigation

I entered an incorrect password while unlocking the server, then signed in successfully. To locate the failed attempt, I searched a 15-minute window around the test.

```spl
index=windows_security EventCode=4625
```

**Result** — Splunk returned two failures on `Home_Server`, **2.409 seconds apart**. The search confirmed that failed logons were reaching Splunk. Timing alone could not establish whether both records came from the same unlock attempt.

![Two Windows 4625 events on Home_Server at 14:09:28.669 and 14:09:31.078](Screenshots/04-Failed-Login-Investigation.png)

[Review the event timeline and evidence](Documentation/Failed-Logon-Review.md) · [Open the authentication searches](SPL-Queries/02-Authentication.md)

## Collection and validation

The domain controller sent its Security log over a VirtualBox host-only network to Splunk Enterprise on the Windows host. I checked the incoming records before building the dashboard.

| Check | What I verified |
| --- | --- |
| [Forwarding](Documentation/Lab-Setup.md) | The VM could reach the receiver on TCP 9997 and events appeared in `windows_security`. |
| [Event time](Documentation/Troubleshooting.md) | Correcting the VM clock brought new events back into recent searches. |
| [Field extraction](SPL-Queries/01-Collection.md) | After restoring text output, I could group fresh events by `EventCode`. |

<details>
<summary>Event breakdown by Windows event code</summary>

![Statistics table grouping 108 events by nine event codes in a separate 15-minute search](Screenshots/03-SPL-Security-Event-Analysis.png)

This search started later than the failed logon search. Each screenshot reflects its own time range.

</details>

<details>
<summary>Incoming Windows Security logs</summary>

![Windows Security records returned by the destination index](Screenshots/02-Windows-Security-Log-Ingestion.png)

</details>

<details>
<summary>Splunk Enterprise on the Windows host</summary>

![Splunk Enterprise home screen](Screenshots/01-Splunk-Homepage.png)

</details>

## Configuration

[Security input](Configurations/inputs.conf) · [Example forwarding destination](Configurations/outputs.conf.example) · [Setup and verification steps](Documentation/Lab-Setup.md)

This home lab covers one reporting server and manual event review. The dashboard can be recreated from the [four panel searches](SPL-Queries/03-Dashboard.md).
