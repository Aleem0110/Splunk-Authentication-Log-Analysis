![Windows Security Monitoring with Splunk Enterprise · Windows Server 2022 home lab](assets/banner.png)

<p align="center">
  <a href="Documentation/Lab-Setup.md"><strong>Lab setup</strong></a> &nbsp; · &nbsp;
  <a href="Documentation/Failed-Logon-Review.md"><strong>Investigation report</strong></a> &nbsp; · &nbsp;
  <a href="SPL-Queries/03-Dashboard.md"><strong>Dashboard SPL</strong></a> &nbsp; · &nbsp;
  <a href="Documentation/Troubleshooting.md"><strong>Troubleshooting</strong></a>
</p>

I built a Splunk dashboard to monitor logons on a Windows domain controller. To test the setup, I deliberately entered an incorrect password while unlocking the server, then looked for the failure in Splunk.

<table>
<tr>
<td width="62%" valign="middle">
<a href="Screenshots/05-Security-Monitoring-Dashboard.png"><img src="Screenshots/05-Security-Monitoring-Dashboard.png" width="100%" alt="Splunk dashboard with four panels for security events, logon outcomes and reporting hosts"></a>
</td>
<td width="38%" valign="middle">
<strong>60-minute snapshot</strong>
<br><br>
<strong>420</strong> Windows Security events<br>
<strong>135</strong> successful logons<br>
<strong>2</strong> failed logons<br>
<strong>1</strong> reporting host
<br><br>
<a href="SPL-Queries/03-Dashboard.md">View panel searches →</a>
</td>
</tr>
</table>

## Investigating a failed unlock

I narrowed the search to the 15 minutes around the test and filtered for Windows event **4625**.

```spl
index=windows_security EventCode=4625
```

| Local time · 23 Dec 2026 | Reporting host | Event | Elapsed |
| --- | --- | --- | ---: |
| 14:09:28.669 | `Home_Server` | Failed logon | — |
| 14:09:31.078 | `Home_Server` | Failed logon | +2.409 s |

**Finding** — Splunk captured two failures on the test server. Their timing was consistent with the exercise, but the two timestamps alone could not tell me whether one unlock attempt produced both records.

[Read the investigation report →](Documentation/Failed-Logon-Review.md) &nbsp; · &nbsp; [Compare 4624 and 4625 searches](SPL-Queries/02-Authentication.md)

## Lab evidence

Select a screenshot to open the full capture. Each search shows its own time range.

| Security log ingestion | Event code breakdown | Failed logon results |
| :---: | :---: | :---: |
| [![Windows Security log records](Screenshots/02-Windows-Security-Log-Ingestion.png)](Screenshots/02-Windows-Security-Log-Ingestion.png) | [![SPL counts by EventCode](Screenshots/03-SPL-Security-Event-Analysis.png)](Screenshots/03-SPL-Security-Event-Analysis.png) | [![Two 4625 records](Screenshots/04-Failed-Login-Investigation.png)](Screenshots/04-Failed-Login-Investigation.png) |

## Collection and troubleshooting

The Universal Forwarder on the Windows Server 2022 VM sent Security events to Splunk Enterprise on my Windows PC over a VirtualBox host-only network.

| Problem | Resolution | Verification |
| --- | --- | --- |
| Ping worked, but forwarding failed | Scoped an inbound firewall rule to the lab network | TCP 9997 was reachable and events appeared in `windows_security` |
| Recent searches missed events | Corrected the VM clock | Fresh event timestamps aligned with ingestion time |
| Events were visible but missing from counts by code | Restored text collection with `renderXml = false` | Fresh records exposed the `EventCode` field |

[Collection checks](SPL-Queries/01-Collection.md) · [Security input](Configurations/inputs.conf) · [Forwarding example](Configurations/outputs.conf.example) · [Splunk home screen](Screenshots/01-Splunk-Homepage.png)
