# Collection searches

Run each block separately in Search & Reporting. Use **Last 15 minutes** to check fresh events. The original ingestion screenshot used **All time**. Check the host and source before filtering by event code.

## Verify incoming formats

```spl
index=windows_security
| stats count by host source sourcetype
```

## Count text events by code

```spl
index=windows_security sourcetype="WinEventLog:Security"
| stats count by EventCode
| sort -count
```

The [event breakdown](../Screenshots/03-SPL-Security-Event-Analysis.png) shows 108 events across nine codes in a 15-minute window. Records without an extracted `EventCode` will be absent from this grouping.
