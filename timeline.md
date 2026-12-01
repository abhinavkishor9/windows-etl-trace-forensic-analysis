# Lab 151 — Investigation Timeline

## Overview

This timeline records the known source-trace activities, Lab 150 test activity, and Lab 151 analysis milestones.

Times are recorded in local India Standard Time (UTC+05:30) where available. The timeline distinguishes known timestamps from analysis steps for which exact execution times were not recorded.

## 1. Source Trace Timeline — Lab 150

| Date | Time (IST) | Event | Evidence / Context |
|---|---|---|---|
| 2026-11-30 | 10:16:15 | ETW trace session started | `Lab150-KernelProcess` |
| 2026-11-30 | 10:16:16 | Trace collection command recorded by Wazuh | `logman.exe` process telemetry |
| 2026-11-30 | 10:20:22 | Controlled Notepad activity started | Test PID 27092 |
| 2026-11-30 | 10:20:27 | Controlled Notepad observation period ended | Approximately five-second test |
| 2026-11-30 | 10:21:34 | ETL last-write time recorded | Source ETL filesystem metadata |

### Source Trace Information

| Field | Value |
|---|---|
| Trace Session | `Lab150-KernelProcess` |
| Source File | `kernel-process-trace.etl` |
| Source Path | `C:\DFIR-Lab150\traces\kernel-process-trace.etl` |
| ETL Size | 27,746,304 bytes |
| Events Lost | 0 reported in trace header |
| Buffers Lost | 0 reported in trace header |
| Buffers Written | 3,387 reported in trace header |

The loss counters are trace-reported values and do not establish complete system telemetry coverage.

## 2. Controlled Process Activity

| Date | Time (IST) | Process | PID | Observation |
|---|---|---|---|---|
| 2026-11-30 | 08:00:58 | Notepad | 4140 | Existing process predating the test |
| 2026-11-30 | 10:20:22 | Notepad | 27092 | PID aligns with the controlled test |
| 2026-11-30 | 10:20:27 | Notepad | 27092 | Test observation period ended |

PID 4140 was not part of the controlled test based on its recorded start time.

The Lab 150 process termination command used a process-name-based stop operation. This broad command could affect multiple Notepad processes and was not limited to the test PID. This is recorded as a lab execution caveat.

## 3. Lab 151 Analysis Milestones

| Sequence | Activity | Observation |
|---|---|---|
| 1 | Lab workspace created | Structured directories prepared for evidence, parsing, analysis, timeline, and reports |
| 2 | Source ETL identified | Lab 150 trace located |
| 3 | ETL metadata reviewed | File size and filesystem timestamps examined |
| 4 | ETL preservation workflow initiated | Original and working copy separation established |
| 5 | `tracerpt.exe` summary/report processing | Trace metadata outputs generated |
| 6 | ETL converted to XML | XML output generated |
| 7 | ETL converted to CSV | CSV output generated |
| 8 | XML file examined | Root element identified as `Events` |
| 9 | XML node counts validated | 272,721 Event and 272,721 System nodes confirmed |
| 10 | Initial PowerShell event extraction attempted | `$Events.Count` returned 0 |
| 11 | Sample event selection attempted | `$SampleEvent` and `$SampleKernelEvent` were null |
| 12 | Null-valued method error observed | Event selection failed because the sample event was null |
| 13 | XML structure re-examined | Namespace-independent XPath confirmed Event and System nodes |
| 14 | Provider extraction attempted | XPath syntax error encountered |
| 15 | Corrected provider XPath proposed | Validation required before continuing |

## 4. XML Analysis Findings

| Item | Observation |
|---|---|
| XML File | `etl-events.xml` |
| File Size | 332,993,249 bytes |
| Root Element | `Events` |
| Event Nodes | 272,721 |
| System Nodes | 272,721 |
| Header Nodes | 0 |
| XML Namespace | Windows Event XML namespace |
| First Event Provider GUID | `{9e814aad-3204-11d2-9a82-006008a86939}` |
| First Event Provider Name | Not populated |

The first event's Provider GUID identifies the Windows Kernel Trace provider, not the Kernel-Process provider.

## 5. Analysis Status

| Investigation Area | Status |
|---|---|
| Evidence identification | Completed |
| XML conversion | Completed |
| XML structure validation | Completed |
| Event count validation | Completed |
| Event collection extraction | Requires corrected execution |
| Provider inventory | Pending |
| Kernel-Process event analysis | Pending |
| PID 27092 correlation | Pending |
| Timeline reconstruction from ETL events | Pending |
| Trace quality assessment | Metadata available; detailed assessment pending |
| Final conclusions | Pending |

## 6. Timeline Caveats

- Filesystem timestamps are not automatically equivalent to event timestamps.
- The ETL event timestamps must be interpreted with appropriate time-zone awareness.
- The trace header included a timestamp offset of `+05:29`, while the host time zone is India Standard Time (`+05:30`). This discrepancy should be validated before precise time correlation.
- PID 4140 predates the controlled Notepad test.
- PID 27092 aligns with the Lab 150 test but must be confirmed against ETL evidence before final attribution.
- The ETL's zero loss counters do not establish that every possible system event was captured.
- Lab 151 analysis execution times were not all recorded and are therefore not fabricated in this timeline.

## Conclusion

The timeline establishes the source trace context, controlled process activity, and the sequence of Lab 151 analysis and troubleshooting milestones.

Detailed event chronology remains pending successful extraction of the ETL event collection and provider inventory.
