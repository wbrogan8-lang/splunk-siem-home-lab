# Splunk SIEM Home Lab

## Project Overview

I created this home lab to gain hands-on experience with Splunk Enterprise and better understand how a SOC analyst collects, searches, and investigates security events.

The goal was to generate my own Linux authentication logs, import them into Splunk, investigate failed authentication attempts, and create a security monitoring dashboard.

## Tools and Environment

- VMware Workstation Pro
- Kali Linux
- Splunk Enterprise
- Linux command line
- Search Processing Language (SPL)
- Regular expressions (Regex)

## Lab Objectives

- Install and configure Splunk Enterprise.
- Generate successful and failed authentication events.
- Collect and export Linux system logs.
- Import and index security events in Splunk.
- Perform basic security investigations using SPL.
- Create a security monitoring dashboard.
- Configure an alert for repeated failed authentication attempts.

## Log Collection

Rather than downloading sample logs, I generated my own authentication events within my Kali Linux virtual machine. This included successful sudo sessions and intentionally entering incorrect passwords.

I used journalctl to collect the authentication logs and exported them into an auth.log file, which I manually uploaded into Splunk.

## Investigation Results

| Security Metric | Result |
|---|---:|
| Total indexed events | 35 |
| Failed password attempts | 3 |
| Successful privileged sessions | 11 |
| Failure-related log events | 2 |
| Unique privileged commands | 10 |
| Dashboard panels | 6 |
| Configured security alerts | 1 |

## Security Dashboard

I created a dashboard using Splunk Dashboard Studio to visualize authentication activity. The dashboard includes four color-coded security metrics, an authentication activity timeline, and a chart showing privileged command activity.

![Linux Authentication Security Dashboard](screenshots/09-security-dashboard.png)

## Security Alert

I configured an hourly scheduled alert to detect sudo authentication events containing three or more incorrect password attempts.

The detection search successfully identified the failed authentication activity in my dataset.

## Lessons Learned

This project helped me understand how security logs are generated, collected, indexed, and analyzed. I also learned that the number of log events does not always represent the actual number of authentication attempts.

Creating the dashboard gave me a better understanding of how security analysts can use visualizations to monitor activity and identify events that may require further investigation.

## Lab Limitations and Future Improvements

This was a beginner lab using manually uploaded logs from a single virtual machine. The alert was configured and its detection search was verified, but automatic alert triggering was not tested.

In the future, I would like to expand this lab by implementing continuous log collection, adding additional data sources, and developing more advanced detection searches.

## Additional Project Documentation

- [SPL Searches and Results](splunk-queries.md)
- [Lab Screenshots](screenshots/)
