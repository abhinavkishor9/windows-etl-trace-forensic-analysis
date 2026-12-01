# Lab 151 — Investigation Notes

## Investigation Overview

| Field | Details |
|---|---|
| Lab | 151 — ETL Trace Forensic Analysis |
| Host | DESKTOP-9MMM37V |
| Operating System | Windows Pro, Build 26200 |
| Shell | PowerShell 7.7.0 |
| Source Lab | Lab 150 — Windows ETW Provider Investigation |
| Source ETL | `C:\DFIR-Lab150\traces\kernel-process-trace.etl` |
| Analysis Workspace | `C:\DFIR-Lab151` |
| Primary Utility | `tracerpt.exe` |
| Evidence Type | Windows ETL trace |
| Analysis Status | XML structure validated; provider extraction troubleshooting in progress |

## Investigation Objective

Examine a previously collected Windows ETL trace to understand its metadata, structure, provider information, event contents, process-related telemetry, and timeline potential.

The investigation also evaluates evidence preservation and the reliability of derived analytical outputs.

## 1. Evidence Source

The source trace was generated during Lab 150.

Trace session:

`Lab150-KernelProcess`

Source file:

`C:\DFIR-Lab150\traces\kernel-process-trace.etl`

The ETL was created during the Lab 150 ETW collection exercise and contains Kernel-Process trace activity.

The original ETL was approximately 27.7 MB.

## 2. Lab 150 Activity Context

Lab 150 included a controlled Notepad activity simulation.

Recorded activity:

| Field | Observation |
|---|---|
| Test Process | Notepad |
| Test PID | 27092 |
| Recorded Start | 2026-11-30 10:20:22 +05:30 |
| Recorded End | Approximately 10:20:27 +05:30 |
| Activity Type | Controlled process launch and observation |

An additional Notepad process was observed:

| PID | Recorded Start | Attribution |
|---|---|---|
| 4140 | 2026-11-30 08:00:58 | Predates the controlled test |
| 27092 | 2026-11-30 10:20:22 | Aligns with the controlled test |

PID 4140 must not be attributed to the Lab 150 test solely because it was observed during the same investigation.

## 3. Evidence Preservation

The ETL was copied from the Lab 150 trace directory into the Lab 151 source directory.

Planned preservation workflow:

1. Identify the original ETL.
2. Record filesystem metadata.
3. Copy the ETL into the Lab 151 source directory.
4. Calculate the original SHA-256 hash.
5. Calculate the copied ETL SHA-256 hash.
6. Compare both values.
7. Create a separate working copy.
8. Verify the working copy hash against the preserved source.
9. Conduct parsing and analysis on the working copy.

Hash comparison establishes byte-level equality at the time of comparison, but it does not prove source authenticity or trace completeness.

## 4. ETL Metadata Examination

`tracerpt.exe` was used to generate:

- ETL summary
- ETL report
- XML event output
- CSV event output

The metadata review is intended to identify:

- Trace/session information
- Start and end timestamps, where available
- Event and buffer information
- Event loss indicators
- Providers
- Processing warnings
- Trace characteristics and limitations

The trace header previously reported:

- EventsLost: 0
- BuffersLost: 0

These values indicate that the respective trace loss counters reported no loss. They do not prove that all system activity was captured.

## 5. XML Parsing Findings

XML file:

`C:\DFIR-Lab151\parsed\etl-events.xml`

Observed file size:

`332,993,249 bytes`

The XML file was generated from the ETL using `tracerpt.exe`.

### XML Structure

Observed root element:

`Events`

Confirmed node counts:

| Node | Count |
|---|---:|
| Event | 272,721 |
| System | 272,721 |
| Header | 0 |

The XML contains Windows Event XML namespace declarations on individual Event elements.

### Initial Extraction Failure

The initial event collection was assigned using an extraction method that did not successfully populate `$Events`.

Observed:

```powershell
$Events.Count
```

Result:

```text
0
```

Consequently:

- `$SampleEvent` was null.
- `$SampleKernelEvent` was null.
- Attempting to access `$SampleKernelEvent.SelectSingleNode(...)` produced a null-valued expression error.

The underlying XML was not empty. The event nodes were present and could be found through namespace-independent XPath.

### Namespace-Independent Validation

The following XPath checks confirmed the XML structure:

```powershell
$XMLData.SelectNodes("//*[local-name()='Event']").Count
```

Result:

`272721`

```powershell
$XMLData.SelectNodes("//*[local-name()='System']").Count
```

Result:

`272721`

```powershell
$XMLData.SelectNodes("//*[local-name()='Header']").Count
```

Result:

`0`

The event collection requires a corrected extraction method.

## 6. Provider Identification

The first XML event showed the following Provider structure:

- Provider GUID was present.
- Provider Name was not populated in that event.

The first event's provider GUID was:

`{9e814aad-3204-11d2-9a82-006008a86939}`

This GUID corresponds to Windows Kernel Trace, rather than the Microsoft-Windows-Kernel-Process provider GUID.

The Kernel-Process provider GUID used during Lab 150 was:

`{22FB2CD6-0E7B-422B-A0C7-2FAD1FD0E716}`

Provider identification must rely on the GUID where provider names are missing.

### Provider Extraction Status

A provider extraction command using an incomplete XPath expression generated errors.

A corrected approach was proposed using:

```powershell
$XMLData.SelectNodes("//*[local-name()='Provider' and @Guid]")
```

The provider inventory and event counts still require successful execution and validation.

No final provider event counts are documented until extraction is confirmed.

## 7. Process Activity Analysis

The planned process analysis focuses on:

- Process creation-related events
- Process termination-related events
- PID and thread identifiers
- Provider GUID
- Event ID
- Timestamp
- Event payload
- Process name, where available
- Parent PID, where available
- Command line, where available
- Image path, where available

The Lab 150 test PID is 27092.

The test PID should be correlated against ETL event timestamps and payload fields before attribution.

A PID appearing in an event does not automatically establish that the event represents process creation or termination. Event metadata and payload interpretation are required.

## 8. Timeline Analysis

The planned timeline includes:

- Trace start information
- Trace end information, where available
- Process activity events
- Event timestamps
- Provider
- Event ID
- PID
- Payload
- Controlled Notepad activity window

Timeline correlation requires consistent time-zone handling.

The Lab 150 activity log uses local time with UTC+05:30. ETL timestamps may use another timestamp representation or offset. Time-zone conversion must be validated before precise event correlation.

## 9. Evidence Versus Interpretation

| Evidence | Interpretation | Limitation |
|---|---|---|
| ETL exists | Trace artifact is available for examination | Does not prove completeness |
| ETL hash comparison | Copies are byte-identical at comparison time | Does not establish source authenticity |
| XML root is `Events` | Output contains event records | Root name alone does not establish parsing success |
| 272,721 Event nodes | XML contains this number of Event elements | Does not equal unique processes or malicious events |
| 272,721 System nodes | Each counted Event node has a System node | Does not establish every field is populated |
| Provider GUID present | Provider can potentially be identified | Some provider Name attributes are absent |
| PID 27092 recorded in Lab 150 | Controlled test process was observed during Lab 150 | Must correlate with Lab 151 trace events |
| Zero loss counters in trace header | No loss was reported by these counters | Does not establish full telemetry coverage |

## 10. Limitations

- The ETL trace is configured telemetry, not a complete record of every system event.
- Provider selection, keywords, level, session settings, and OS behavior affect event availability.
- Provider Name fields may be missing from event XML.
- XML conversion creates derived output.
- XML output is large and requires resource-aware processing.
- The initial event collection was empty because extraction failed.
- Provider inventory extraction has not yet been fully validated.
- No confirmed malicious activity finding is established.
- Event absence cannot be interpreted as proof that activity did not occur.

## 11. Investigation Conclusion

The ETL artifact was successfully converted into XML, and the XML structure was validated.

The XML contains 272,721 Event nodes and 272,721 System nodes. The first event contains a Provider GUID but no populated Provider Name.

The initial PowerShell event extraction returned zero events, and the subsequent provider extraction command contained a malformed XPath expression. Namespace-independent XPath was used to confirm the underlying XML structure and to guide corrected extraction.

Provider inventory, process-event correlation, timeline reconstruction, and final suspicious-activity assessment remain dependent on successful extraction and validation.

The investigation therefore remains focused on parser correctness, provider identification, and reproducible analysis rather than unsupported conclusions.
