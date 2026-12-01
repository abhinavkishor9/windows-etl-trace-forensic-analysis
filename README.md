# Lab 151 — ETL Trace Forensic Analysis

## Overview

Lab 151 focuses on forensic examination of Windows Event Trace Log (ETL) files generated through Event Tracing for Windows (ETW).

The investigation uses the ETL trace generated during Lab 150, where a custom Kernel-Process ETW trace was collected and controlled Notepad activity was simulated. Instead of generating new telemetry, this lab focuses on preserving the trace, parsing its contents, examining provider and event metadata, extracting analytical outputs, and troubleshooting XML parsing issues encountered during the investigation.

The lab demonstrates how ETL evidence can be examined while maintaining a distinction between raw evidence, derived artifacts, observations, and analytical conclusions.

## Objectives

- Preserve the original ETL artifact and create a working copy.
- Calculate and compare SHA-256 hashes.
- Examine ETL metadata using `tracerpt.exe`.
- Convert ETL data into XML and CSV formats.
- Identify provider information and event metadata.
- Examine process-related events and event payloads.
- Investigate the Notepad activity simulated in Lab 150.
- Build a chronological timeline.
- Troubleshoot XML namespace and event extraction issues.
- Document limitations and evidence-based findings.

## Lab Environment

| Component | Details |
|---|---|
| Host | DESKTOP-9MMM37V |
| Operating System | Windows Pro, Build 26200 |
| Shell | PowerShell 7.7.0 |
| ETL Source | Lab 150 Kernel-Process trace |
| Source ETL | `C:\DFIR-Lab150\traces\kernel-process-trace.etl` |
| Lab Workspace | `C:\DFIR-Lab151` |
| Primary Analysis Utility | `tracerpt.exe` |
| Trace Format | ETL |
| XML Output | `etl-events.xml` |

## Source Evidence

The source ETL was generated during Lab 150.

The trace session was named:

`Lab150-KernelProcess`

The source ETL was approximately 27.7 MB. The trace header reported zero events lost and zero buffers lost. These values represent the trace's reported loss counters and do not prove that every possible system event was captured.

Lab 150 included a controlled Notepad process activity test. The recorded test process was PID 27092, with activity beginning around 2026-11-30 10:20:22 local time. An older Notepad process, PID 4140, was also observed and must not be attributed to the controlled test.

## Investigation Workflow

1. Establish the analysis workspace and system baseline.
2. Identify the source ETL and document its filesystem metadata.
3. Preserve the original ETL and verify the copied file using SHA-256.
4. Create a working copy for analysis.
5. Generate ETL metadata summaries and reports using `tracerpt.exe`.
6. Convert the ETL into XML and CSV outputs.
7. Examine the XML structure and event count.
8. Extract provider information and event metadata.
9. Investigate process-related events and the Lab 150 test PID.
10. Build an event timeline.
11. Evaluate trace quality, parsing issues, and analytical limitations.
12. Verify artifact integrity and document the investigation.

## Directory Structure

```text
C:\DFIR-Lab151
├── source
│   └── kernel-process-trace-original.etl
├── working-copy
│   └── kernel-process-trace-analysis.etl
├── metadata
│   ├── system-baseline.csv
│   ├── original-etl-file-metadata.txt
│   ├── etl-summary.txt
│   ├── etl-report.xml
│   └── etl-metadata-review.txt
├── parsed
│   ├── etl-events.xml
│   └── etl-events.csv
├── analysis
│   ├── provider-inventory.csv
│   ├── provider-event-counts.csv
│   ├── event-index.csv
│   ├── kernel-process-events.csv
│   ├── kernel-process-eventid-counts.csv
│   ├── pid-27092-events.csv
│   ├── notepad-related-events.csv
│   ├── process-field-events.csv
│   ├── keyword-review.csv
│   └── provider-guid-counts.csv
├── timeline
│   ├── complete-etl-timeline.csv
│   ├── kernel-process-timeline.csv
│   └── lab150-activity-window.csv
├── evidence
│   ├── etl-preservation-verification.csv
│   ├── final-integrity-verification.csv
│   ├── artifact-inventory.csv
│   └── hash-inventory.csv
├── logs
└── reports
    └── etl-forensic-analysis-report.md
```

## Evidence Preservation

The source ETL is copied into the Lab 151 source directory and retained separately from the working copy.

SHA-256 hashes are calculated to compare:

- Lab 150 source ETL
- Lab 151 preserved ETL
- Lab 151 working copy

Hash comparison helps establish whether the copies are byte-identical at the time of verification. It does not establish the authenticity of the original evidence or validate the completeness of the trace.

## Initial Findings

- The original ETL was available from Lab 150.
- The ETL was approximately 27.7 MB.
- `tracerpt.exe` was used to generate summary, report, XML, and CSV outputs.
- The generated XML file was approximately 333 MB.
- The XML root element was `Events`.
- The XML contained 272,721 `Event` nodes and 272,721 `System` nodes.
- The XML did not contain nodes named `Header` in the tested XPath.
- The initial `$Events` collection returned zero because the event extraction/assignment did not work as expected.
- `$SampleEvent` and `$SampleKernelEvent` were null as a result of the empty collection.
- The XML uses the Windows Event XML namespace.
- The first event contained the Windows Kernel Trace provider GUID rather than a populated provider Name attribute.
- A subsequent provider extraction command contained a malformed XPath expression and generated errors.
- A corrected namespace-independent XPath approach was proposed for retrieving Provider nodes, but provider inventory extraction still requires successful validation.

## Troubleshooting Highlights

### Empty Event Collection

The initial `$Events.Count` returned `0`, even though the XML file contained 272,721 event nodes.

The XML document was subsequently confirmed to have the root element `Events`. Namespace-independent XPath confirmed the presence of Event and System nodes.

### Provider Name Limitations

The first XML event had a Provider GUID but no Provider Name attribute. Provider identification should therefore use GUIDs where names are absent, rather than depending exclusively on the Name attribute.

### Malformed XPath

An earlier provider extraction command had an incomplete XPath expression. The corrected approach should be tested independently before building the provider inventory or continuing event analysis.

### Large XML Output

The XML file is approximately 333 MB. Broad searches and repeated traversal of the entire XML document can consume considerable memory and time.

## Limitations

- ETL event availability depends on trace configuration, provider, keyword, level, and session settings.
- The trace is not a complete record of every Windows activity.
- Provider names may be missing from some XML event records.
- XML conversion creates a derivative artifact and may affect event presentation.
- The XML output is large and requires careful processing.
- Event presence alone does not establish malicious activity.
- Process attribution requires timestamp, PID, payload, provider, and contextual validation.
- Provider inventory extraction has not yet been fully validated.
- No final malicious-activity conclusion is made at this stage.

## Conclusion

Lab 151 demonstrates the forensic workflow for examining Windows ETL traces, preserving evidence, creating analytical copies, converting traces into readable formats, inspecting XML structure, troubleshooting event extraction, and preparing provider and timeline analysis.

The investigation emphasizes evidence integrity, reproducibility, careful parsing, and the importance of validating analytical commands before drawing conclusions.

## Tools

- Windows Event Tracing for Windows (ETW)
- `tracerpt.exe`
- PowerShell 7
- XML/XPath
- SHA-256 hashing
- CSV-based analysis

## Skills Demonstrated

- ETL evidence handling
- Trace metadata analysis
- Event parsing
- Provider identification
- XML troubleshooting
- Process-event investigation
- Timeline construction
- Hash verification
- DFIR documentation
- Evidence-based reporting
