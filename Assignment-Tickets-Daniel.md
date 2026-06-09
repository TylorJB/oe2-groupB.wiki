# 104: SSH Brute-Force Detection for Centralized Logs
## Assess log formatting
### display all centralized logs
```bash
sudo find /var gives this /var/log/remote
```
This should give a long readout of all the logged files.

### Confirm sshd.log logs exist
<img width="272" height="21" alt="image" src="https://github.com/user-attachments/assets/487364ca-a712-4feb-a6ee-00938d1f3066" />

### print the logs contents
```bash
sudo cat /var/log/remote/app-b/sshd.log
```
<img width="1082" height="479" alt="image" src="https://github.com/user-attachments/assets/2340d7ef-b130-46ce-8404-e88faa3f6d78" />

### Find and assess a logged failure
<img width="894" height="19" alt="image" src="https://github.com/user-attachments/assets/4b8590bf-08bb-4c48-b38d-b4dad9726e61" />
We are required to extract the timestamp, hostname, and source IP.
Since the IP always follows "from" we can read the numbers after that.




