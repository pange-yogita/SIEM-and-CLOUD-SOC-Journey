# Day 01 - My SIEM and Cloud SOC Analyst Journey

## Overview

Today was my first day learning SIEM, Microsoft Sentinel, KQL, and MITRE ATT&CK.

I already had experience with networking, Wireshark, Zeek, Sysmon, PCAP analysis, and Kali Linux, but today I started learning how security analysts actually monitor and investigate activity using SIEM tools.

## What I Learned About SIEM

I learned that SIEM (Security Information and Event Management) helps organizations collect, correlate, and investigate security logs from multiple sources.

### SIEM Workflow

Collect → Store → Correlate → Alert → Investigate

## Log vs Alert vs Incident

- Log = Raw event
- Alert = Suspicious activity detected by rules
- Incident = Security case requiring investigation

## Microsoft Sentinel Architecture

Windows Logs → Data Connector → Log Analytics Workspace → Analytics Rules → Alert → Incident → Investigation

## KQL Fundamentals

- take
- where
- project
- sort
- summarize

## Important Event IDs

- 4624 = Successful Login
- 4625 = Failed Login
- 4688 = Process Creation
- 4720 = User Created
- 4728 = User Added To Group

## MITRE ATT&CK

- T1110 = Brute Force
- T1059 = PowerShell
- T1078 = Valid Accounts

## Personal Reflection

Understanding SIEM correlation was the biggest breakthrough for me. Initially I thought SIEM mainly stored logs, but now I understand that its real value comes from connecting multiple events and identifying suspicious patterns.

## Day 1 Outcome

✅ SIEM Fundamentals
✅ Sentinel Architecture
✅ KQL Basics
✅ First Investigation Completed


