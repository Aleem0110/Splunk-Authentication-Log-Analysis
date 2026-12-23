# Dashboard searches

Run each block separately in Search & Reporting. Select **Last 60 minutes**. Save each search as a Single Value panel on the Windows Security Monitoring dashboard.

The [dashboard screenshot](../Screenshots/05-Security-Monitoring-Dashboard.png) shows one capture. Each panel counts matching records except Monitored Hosts, which counts distinct reporting hosts. The logon searches require an extracted `EventCode` field.

## Total Security Events

```spl
index=windows_security
| stats count
```

## Successful Logons

```spl
index=windows_security EventCode=4624
| stats count
```

## Failed Logons

```spl
index=windows_security EventCode=4625
| stats count
```

## Monitored Hosts

```spl
index=windows_security
| stats dc(host)
```
