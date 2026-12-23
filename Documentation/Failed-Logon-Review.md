# Failed logon review · Windows Event 4625

**Question** — Could I find a deliberate sign-in failure in Splunk and distinguish it from the background authentication activity on the same server?

## Method

I entered an incorrect password during a controlled server unlock test and then signed in with the correct password. I searched for [failed and successful logons](../SPL-Queries/02-Authentication.md) in the same time window and reviewed the failed event.

| Evidence | How I interpreted it |
|---|---|
| Event time and host | Narrowed the search to the test system and time window |
| Account For Which Logon Failed | Identified the target account separately from the reporting subject |
| Failure Reason, Status and Sub Status | Checked the reason Windows recorded for rejecting the attempt |
| Logon Type | Checked how the request reached Windows |
| Workstation and Source Network Address | Looked for origin information where Windows supplied it |

## Finding

The test produced searchable authentication failures. The dashboard captured **two failed logon events** across one reporting host. The exercise explains an expected failure. The aggregate count alone cannot establish that both records came from that test, or that a specific success followed either failure.

**Assessment** — Expected lab activity for the deliberate attempt. The capture provides insufficient evidence to classify either count as an attack. An unexplained failure would warrant reviewing nearby attempts for the same account, source and logon type before drawing a conclusion.

## Dashboard snapshot

| Rolling 60-minute panel | Value | Interpretation |
|---|---:|---|
| Total Security Events | 420 | All matching events in the index |
| Successful Logons | 135 | Records with EventCode 4624, including possible service activity |
| Failed Logons | 2 | Records with EventCode 4625 |
| Monitored Hosts | 1 | Distinct hosts reporting during this window |

The logon panels cover a subset of the total. Counts change as the window moves. Historical XML records without an extracted EventCode can contribute to the total while being absent from the logon panels.
