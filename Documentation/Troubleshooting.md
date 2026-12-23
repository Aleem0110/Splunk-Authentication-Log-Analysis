# Troubleshooting record

## The VM could ping the host but could not forward logs

The VM reached the host by ICMP, but the TCP test failed. On the receiver, `netstat -ano | findstr :9997` showed a listening socket. I scoped an inbound Windows Firewall rule to the host-only interface address and lab subnet. After the change, the VM returned `TcpTestSucceeded : True` for the following test.

```powershell
Test-NetConnection -ComputerName 192.168.56.1 -Port 9997
```

I verified delivery separately by searching the destination index for the server's Security events.

## Events appeared in the future

I compared event time with index time, checked the source timestamp in raw XML and inspected the server clock. Changing the display time zone did not resolve the discrepancy. The VM clock was ahead. After correcting the server date and time, I verified that fresh events aligned with ingestion time.

Earlier records kept their original timestamps. I did not verify long-term clock synchronization. The time zone overrides tested during diagnosis are excluded from the configuration examples.

## Recent events disappeared from the EventCode breakdown

The index still returned events. Grouping by sourcetype showed XML records during the diagnostic window. The searches relied on a field that was missing from those records. I checked the raw EventID, restored text collection with `renderXml = false`, restarted the forwarder and verified that fresh records appeared in the EventCode breakdown.
