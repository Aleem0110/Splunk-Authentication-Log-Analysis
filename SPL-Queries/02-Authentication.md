# Authentication searches

Run each block separately in Search & Reporting. Select **Last 15 minutes** for a fresh test or set an absolute range around a past test. Expand a matching event to review the target account, logon type and failure reason. An empty search can also mean that EventCode was not extracted.

## Review failed logons

```spl
index=windows_security EventCode=4625
```

## Review successful logons

```spl
index=windows_security EventCode=4624
```

## Optional follow-up search for timestamps and hosts

```spl
index=windows_security EventCode=4625
| table _time host EventCode
```
