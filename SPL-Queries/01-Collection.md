# Collection searches

Run each block separately in Search & Reporting. Select **Last 60 minutes**. Check the first result for the expected host. The second query selects text records only.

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
