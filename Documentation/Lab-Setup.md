# Collecting Windows Security events

## What I built

I used a Windows Server 2022 domain controller as the single log source. Splunk Enterprise ran on the physical Windows host. This let me test collection and search independently of the domain controller.

```mermaid
flowchart TD
    A["Windows Server 2022 · Security channel"] --> B["Universal Forwarder"]
    B -->|"Host-only network · TCP 9997"| C["Splunk Enterprise on Windows"]
    C --> D["windows_security index"]
    D --> E["SPL searches and dashboard"]
```

## Deployment record

| Component | Lab setting | Verification |
|---|---|---|
| VirtualBox | Existing internal AD network plus a second host-only adapter | The VM reached the receiver without changing the AD subnet |
| Receiver | 192.168.56.1 on TCP 9997 | A TCP test from the VM succeeded after the firewall change |
| Storage | Events index named `windows_security`, configured limit 1 GB | Search returned Windows Security events |
| Collection | Security channel, text format | Fresh events exposed the EventCode field |
| Dashboard | Four Single Value panels, last 60 minutes | One distinct reporting host |

## Configuration and validation

1. In Splunk Web, create the events index and enable receiving on TCP 9997.
2. Keep domain traffic on the original adapter. Disable DNS registration on the host-only adapter. Scope the receiver's inbound firewall rule to its lab IP and the lab subnet.
3. Install the Universal Forwarder on the server. Select the Security channel and set the receiving indexer. This lab used the installer to configure the destination.
4. In the forwarder's `etc\system\local` directory, merge the [input stanza](../Configurations/inputs.conf) into the existing configuration. The [output example](../Configurations/outputs.conf.example) illustrates the destination. It uses a sample group name and is not an export. Preserve existing settings.
5. Check the effective input from the forwarder's bin directory in PowerShell with `.\splunk.exe btool inputs list WinEventLog://Security --debug`. Restart the forwarder after changes.
6. Run the [collection checks](../SPL-Queries/01-Collection.md). Compare a fresh event with its Windows Event Viewer record. A successful TCP test alone cannot confirm indexing.

Only the server reported events in this capture. The Windows 11 client was part of the AD lab but did not supply a second log stream. The forwarding example does not configure TLS.
