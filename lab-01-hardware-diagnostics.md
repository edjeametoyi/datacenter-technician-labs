# Lab 01 — Hardware Identification and Diagnostics

**Status: In progress.** This report separates an AI-operated workstation inspection from an AI-authored tabletop scenario. It does not claim that the portfolio owner personally performed the inspection.

## Scope and method

The assistant used read-only Windows graphical tools on a training workstation, not a production server. No physical hardware was opened, replaced or repaired.

System Information showed the system, CPU and baseboard. Task Manager's Performance view showed CPU, memory, storage and network adapters. Windows Storage and Disks & volumes reported capacity and drive status. Event Viewer was used to examine recent System warnings; its filter was cleared afterward.

Exact device details, identifiers and raw logs are omitted. An OS health status is not an independent physical test. A warning alone does not establish hardware failure; repeated events need correlation and further investigation.

## Simulated incident: lost power redundancy

**Scenario only:** A fictional server remains online. PSU 1 is healthy, PSU 2 has failed, redundancy is lost, and there is no current outage. No real server was accessed.

Proposed response: Validate the alert against monitoring and the asset record, record the component and load, and notify operations. Assess the risk of another power failure and confirm the remaining supply can support the load. Obtain authorization, a compatible spare and a maintenance plan. An authorized technician would follow vendor and site safety procedures. After an approved repair, verify both supplies and redundancy, confirm the alert clears, monitor for recurrence and document the outcome. These steps were not performed.

## Remaining work

The prescribed PowerShell exercises and evidence screenshots were not performed in this inspection. The main portfolio continues to list this lab as Planned until the actual training and documentation are completed.
