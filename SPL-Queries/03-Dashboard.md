# Dashboard searches

Run each block separately in Search & Reporting. Select **Last 60 minutes**. Save each search as a Single Value panel on the Windows Security Monitoring dashboard.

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
