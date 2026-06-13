# 2.X SSH Brute-Force Detection for Centralized Logs

## Ticket Information

**Ticket ID:** 104  
**Priority:** HIGH  
**Date Received:** 1 June 2026  
**Date Resolved:** [Date Completed]

### Task Description

Develop a custom Nagios plugin capable of detecting SSH brute-force attacks by analysing centralized SSH authentication logs stored on the management server. The solution must aggregate failed login attempts across multiple hosts and integrate with the existing Nagios and Slack monitoring infrastructure.

---

## Investigation

### Assess Centralized Log Structure

To determine the available log sources, the centralized logging directory was examined:

```bash
sudo find /var/log/remote
```

The output confirmed that SSH authentication events were stored in:

```text
/var/log/remote/app-b/sshd.log
/var/log/remote/db-b/sshd.log
/var/log/remote/backup-b/sshd.log
```

Although the ticket referred to `auth.log`, the environment stores SSH authentication events in `sshd.log`.

### Examine SSH Log Format

Example log entry:

```text
Jun 9 02:52:34 app-b sshd[967241]: Failed password for group-b from 4.237.203.105 port 39076 ssh2
```

The following fields were identified:

| Field | Value |
|---------|---------|
| Timestamp | Jun 9 02:52:34 |
| Hostname | app-b |
| Source IP | 4.237.203.105 |

---

## Log Parsing Design

The source IP address was extracted by locating the field containing the word:

```text
from
```

and selecting the following field.

This approach was selected because failed SSH log entries can contain variable-length usernames, such as:

```text
Failed password for group-b from 4.237.203.105
```

or

```text
Failed password for invalid user admin from 4.237.203.105
```

Searching for the word `from` ensures the source IP can always be located regardless of username length.

Example awk logic:

```bash
awk '
{
    for(i=1;i<=NF;i++)
        if($i=="from")
            print $(i+1)
}'
```

Hostname and timestamp fields were extracted using fixed field positions because their location is consistent within the log format.

---

## Implementation

### Plugin Location

```text
/usr/lib/nagios/plugins/check_ssh_bruteforce.sh
```

### Detection Logic

1. Read all centralized `sshd.log` files.
2. Search for `Failed password` events.
3. Extract timestamp, hostname, and source IP.
4. Aggregate failures by source IP across all hosts.
5. Count only events within the configured time window.
6. Return the appropriate Nagios status code.

### Thresholds

| Status | Threshold |
|----------|------------|
| OK | Below 8 failures |
| WARNING | 8-14 failures |
| CRITICAL | 15+ failures |

A five-minute detection window was selected to rapidly identify active attacks while reducing false positives caused by occasional user authentication mistakes.

### Nagios Command Definition

```cfg
define command {

    command_name    check_ssh_bruteforce
    command_line    $USER1$/check_ssh_bruteforce.sh

}
```

### Nagios Service Definition

```cfg
define service {

    use                     generic-service
    host_name               [HOSTNAME]
    service_description     SSH Brute Force Detection
    check_command           check_ssh_bruteforce

}
```

---

## Resolution Steps

1. Examined the centralized logging structure.
2. Identified SSH authentication logs on all managed hosts.
3. Analysed the SSH log format and identified required fields.
4. Designed a parsing method to reliably extract source IP addresses.
5. Developed the custom Nagios plugin in Bash.
6. Installed the plugin in the Nagios plugins directory.
7. Created the Nagios command definition.
8. Created the Nagios service definition.
9. Validated the Nagios configuration.
10. Restarted Nagios and confirmed successful operation.
11. Generated failed SSH login attempts to test WARNING and CRITICAL thresholds.
12. Verified Slack notifications were generated through the existing Nagios integration.

---

## Before and After Evidence

### Before

Insert screenshots showing:

- No brute-force monitoring service present in Nagios
<img width="643" height="157" alt="image" src="https://github.com/user-attachments/assets/5649678a-80cf-449e-831d-d82c8aab33c4" />


### After

Insert screenshots showing:

- Successful plugin execution
<img width="707" height="665" alt="image" src="https://github.com/user-attachments/assets/c90ac3e5-6619-447d-9d2d-d0c48b1b95cc" />

- WARNING state
<img width="708" height="686" alt="image" src="https://github.com/user-attachments/assets/a1e2f254-971f-413b-bc10-62915c66fe0d" />

- CRITICAL state
<img width="704" height="690" alt="image" src="https://github.com/user-attachments/assets/2816bad7-eef1-42a9-b41b-f18635f7df82" />

- Slack notification
<img width="677" height="104" alt="image" src="https://github.com/user-attachments/assets/3cb7700c-3e9e-4dff-8e8a-9fd86a3434fc" />

- Return to OK status after the detection window expires
<img width="695" height="660" alt="image" src="https://github.com/user-attachments/assets/846fd2d5-c72b-42b8-b7bf-8616f01f9a87" />

---

## Tools and Systems Used

- Nagios
- Bash
- grep
- awk
- sed
- date
- rsyslog centralized logging
- Slack integration

---

## Challenges Faced

- The ticket specified `auth.log` files, however the environment stores SSH authentication events in `sshd.log`.
- Log entries contain variable-length username fields, preventing the source IP from always appearing in a fixed position.
- The solution needed to aggregate attacks across multiple hosts rather than evaluating hosts individually.

---

## Lessons Learned

- Centralized logging simplifies security monitoring across multiple systems.
- Aggregating failed login attempts across hosts improves detection of distributed brute-force attacks.
- Nagios custom plugins can be developed using standard Unix tools and integrated into existing monitoring infrastructure.
- Reliable log parsing requires consideration of variations in log formats rather than relying solely on fixed field positions.

---

## Time Taken

**Approximate Time:** Three hours

---

## Correspondence with Requestor

https://request.op-bit.nz/Ticket/Display.html?id=104

---

## References

- Nagios Plugin Development Guidelines
- Linux SSH Logging Documentation
- Course Ticket #104: SSH Brute-Force Detection for Centralized Logs