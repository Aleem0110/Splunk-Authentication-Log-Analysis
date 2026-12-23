# Windows Security Monitoring with Splunk

I collected Security events from a Windows Server 2022 domain controller and used Splunk Enterprise to answer two questions. Could I trace a failed unlock attempt back to the server? Could I distinguish a quiet period from a gap in log collection?

## Dashboard results

| Security events | Successful logons | Failed logons | Reporting hosts |
|---:|---:|---:|---:|
| 420 | 135 | 2 | 1 |

This snapshot covers a rolling 60-minute window. The 135 successes count logon events, including possible background activity. They do not represent 135 people.

[Failed logon investigation](Documentation/Failed-Logon-Review.md) · [Dashboard searches](SPL-Queries/03-Dashboard.md)

## How the lab works

```mermaid
flowchart TD
    A["Windows Server 2022 · Active Directory"] --> B["Universal Forwarder · Security channel"]
    B -->|"TCP 9997 over VirtualBox host-only network"| C["Splunk Enterprise · Windows host"]
    C --> D["windows_security index"]
    D --> E["SPL searches and dashboard"]
```

## Investigating a failed logon

I generated a failed unlock attempt in the lab, then signed in successfully. I started with the following search and reviewed the target account, failure reason, logon type and available source details against the test time.

```spl
index=windows_security EventCode=4625
```

The test accounted for an expected failure. The dashboard alone cannot establish whether both failures involved the same account or whether either was part of an attack.

## Why the counts initially looked wrong

Some records appeared hours ahead of ingestion. Comparing the raw event timestamp with index time led me to the server clock. Correcting the clock fixed fresh events. During that investigation I also saw why a field-based search can return zero results while events are arriving. The XML records lacked the EventCode extraction used by my search.

| Explore the lab | What to look for |
|---|---|
| [Setup and validation](Documentation/Lab-Setup.md) | Network separation, receiver and input settings |
| [Configuration examples](Configurations) | Security channel and receiver destination |
| [Collection checks](SPL-Queries/01-Collection.md) | Reporting host, source format and event distribution |
| [Authentication searches](SPL-Queries/02-Authentication.md) | Windows events 4624 and 4625 |
| [Troubleshooting record](Documentation/Troubleshooting.md) | Firewall, clock skew and field extraction |

**Scope** — A single-source home lab using Splunk Enterprise and manual investigation. The dashboard measures activity within the selected time window.
