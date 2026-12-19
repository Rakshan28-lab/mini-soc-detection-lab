# Mini SOC Detection Lab 
A hands-on Security Operations Center (SOC) lab built using Splunk Enterprise, Windows 11 and Sysmon to collect endpoint telemetry, investigate security events and develop SIEM detection rules.

Project Overview

This project demonstrates a basic SOC analyst workflow:

Collect Windows endpoint telemetry.

Monitor process creation and network connections.

Investigate failed Windows logons.

Develop SPL-based security detections.

Build a Splunk monitoring dashboard.

Configure automated alerts.

Document investigation findings.

Architecture

Endpoint: Windows 11
Telemetry: Sysmon and Windows Security Event Logs
SIEM: Splunk Enterprise
Query Language: Search Processing Language (SPL)

Windows Event Logs and Sysmon telemetry are collected by Splunk and stored in the lab_windows index.

Detection Rules

ID

Detection

D1

PowerShell Process Creation

D2

Suspicious PowerShell Execution

D3

Failed Windows Logons

D4

Suspicious Script Execution

D5

Unusual Network Connections

Dashboard

The Splunk dashboard includes:

Total Windows Events

PowerShell Executions

Failed Windows Logons

Suspicious PowerShell Activity

Top Network Destinations

Windows Event Activity Over Time

Alerts

Suspicious PowerShell Execution

Repeated Failed Windows Logons

Incident Investigation

An incident report documents the investigation of suspicious PowerShell execution indicators, including the event details, investigation findings, MITRE ATT&CK mapping and final classification.

See reports/Incident_Report_001.md.

Repository Structure

mini-soc-detection-lab/
├── architecture/
├── attacks/
├── configs/
├── detections/
├── dashboards/
├── images/
├── reports/
└── README.md

Current Limitations and Future Work

Kali Linux attack simulation and MITRE ATT&CK validation are pending.

The current lab uses the Windows 11 host instead of an isolated Windows VM.

Detection rules will be refined to reduce false positives.

Dashboard screenshots and additional investigation reports will be added.

Skills Demonstrated

SIEM Monitoring

Splunk SPL

Windows Event Log Analysis

Sysmon

Process Investigation

Network Connection Analysis

Security Detection Engineering

Incident Documentation

Project Status: In Progress

Author: Rakshan
