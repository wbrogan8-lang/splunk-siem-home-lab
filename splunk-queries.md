# Splunk SPL Searches

Below are the searches I used during my Splunk SIEM home lab to investigate Linux authentication and privileged command activity.

## 1. View All Security Events

```spl
index=main sourcetype=linux_secure
```

Purpose: Verify that the Linux logs were successfully imported into Splunk.

Result: 35 events.

## 2. Identify Authentication Failures

```spl
index=main sourcetype=linux_secure "authentication failure"
```

Purpose: Search for failed authentication activity.

Result: 1 matching event.

## 3. Identify Incorrect Password Attempts

```spl
index=main sourcetype=linux_secure "incorrect password"
```

Purpose: Locate log entries containing incorrect password attempts.

Result: 1 event reporting 3 incorrect password attempts.

## 4. Count Failure-Related Events

```spl
index=main sourcetype=linux_secure ("authentication failure" OR "incorrect password")
| stats count AS failure_events
```

Purpose: Combine both types of authentication failure messages and count the matching events.

Result: 2 failure-related log events from the same authentication sequence.

## 5. Calculate Total Failed Password Attempts

```spl
index=main sourcetype=linux_secure "incorrect password"
| rex "(?<failed_attempts>\d+) incorrect password attempts"
| stats sum(failed_attempts) AS total_failed_attempts
```

Purpose: Use a regular expression to extract the actual number of incorrect password attempts instead of simply counting log entries.

Result: 3 failed password attempts.

## 6. Count Successful Privileged Sessions

```spl
index=main sourcetype=linux_secure "session opened"
| stats count AS successful_sessions
```

Purpose: Identify and count successful sudo session openings.

Result: 11 privileged sessions.

## 7. Investigate Privileged Commands

```spl
index=main sourcetype=linux_secure "COMMAND=" NOT "incorrect password"
| rex "COMMAND=(?<executed_command>.*)"
| stats count BY executed_command
| sort -count
```

Purpose: Extract logged privileged commands, count their occurrences, and sort them by frequency.

Result: 10 unique command strings across 11 matching events.

## 8. Count Total Security Events

```spl
index=main sourcetype=linux_secure
| stats count AS total_events
```

Purpose: Display the total number of indexed events as a single value on the dashboard.

Result: 35 events.

## 9. Authentication Activity Timeline

```spl
index=main sourcetype=linux_secure
| timechart span=5m fixedrange=false count
```

Purpose: Visualize log activity in five-minute intervals to identify changes in activity over time.

## 10. Detect Repeated Failed Authentication Attempts

```spl
index=main sourcetype=linux_secure "incorrect password"
| rex "(?<failed_attempts>\d+) incorrect password attempts"
| where failed_attempts >= 3
```

Purpose: Identify authentication events containing three or more incorrect password attempts.

Result: 1 matching event.

This search was also used to configure an hourly scheduled security alert. The search was tested successfully, but automatic alert triggering was not tested.

## Key SPL Commands Learned

| Command | Function |
|---|---|
| index | Specifies the index to search |
| sourcetype | Filters events by data type |
| stats count | Counts matching events |
| stats sum | Adds numerical field values |
| rex | Extracts fields using regular expressions |
| sort | Sorts search results |
| timechart | Displays activity over time |
| where | Filters results based on a condition |
| AS | Renames an output field |
| OR | Matches either search condition |
| NOT | Excludes matching results |

## Key Takeaway

One of the most important things I learned was the difference between counting log events and identifying the actual activity recorded within those events. In this lab, two failure-related log entries represented the same authentication sequence, which included three incorrect password attempts.
