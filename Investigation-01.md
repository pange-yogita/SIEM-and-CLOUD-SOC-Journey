## Investigation 01 - Possible Brute Force Activity
# Investigation Objective
Today's goal was to perform my first security investigation and understand how a SOC analyst approaches authentication-related alerts.

# Alert Description
The alert involved multiple failed login attempts followed by a successful login for the same account.

# Observed Events
4625 - Failed Login
4625 - Failed Login
4625 - Failed Login
4624 - Successful Login
What I Observed
The first thing I noticed was the repeated failed login events.

From today's learning:

4625 = Failed Logon
4624 = Successful Logon
A sequence of multiple failed login attempts followed by a successful login can be suspicious because it may indicate a brute-force attack or an unauthorized access attempt.

At this stage, I cannot confirm that an account compromise occurred, but the activity is suspicious enough to require further investigation.

# How I Approached the Investigation
If I were handling this alert in a production SOC environment, these would be my initial investigation steps:

Review the source IP address.
Determine the number of failed login attempts.
Verify whether the successful login originated from the same source.
Check whether the account owner expected the login activity.
Review any actions performed after successful authentication.
Key Findings
# Finding 1
Multiple failed logon attempts were observed before a successful authentication event.

# Finding 2
The login sequence may be consistent with brute-force behavior.

# Finding 3
Additional context would be required to determine whether the successful login was legitimate or malicious.

# MITRE ATT&CK Mapping
Tactic
Credential Access

# Technique
Brute Force

# ATT&CK ID
T1110
Risk Assessment
Initial Severity
High

# Reason
The alert shows repeated authentication failures followed by a successful login. This pattern may indicate that valid credentials were obtained through repeated password attempts.

Although compromise has not been confirmed, the activity warrants immediate review.

# Escalation Scenario
During today's session, I learned that severity should increase if suspicious activity occurs after authentication.

# Example:
4720 - User Account Created
If a new user account is created shortly after the successful login, I would increase the severity to:
Critical
because it may indicate persistence or attacker activity within the environment.

# What I Learned
This investigation helped me understand the importance of SIEM correlation.
Before today, I mostly focused on individual log events. During this exercise, I learned how security analysts connect multiple events together to identify suspicious activity.

# Example:
Failed Login
+
Failed Login
+
Failed Login
+
Successful Login
=
Potential Brute Force Activity
This helped me understand how alerts are generated from related events rather than a single log entry.

# Personal Reflection
This was my first investigation involving Windows authentication events and MITRE ATT&CK mapping.
The exercise helped me better understand the relationship between logs, alerts, incidents, and threat detection.

# It also reinforced an important lesson:

Security investigations are not about making assumptions. They are about collecting evidence, validating findings, and assessing risk based on available information.
