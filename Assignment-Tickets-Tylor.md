# 109: TICKET-A2T4

**Ticket ID:** 109<br>
**Reference:** A2T4<br>
**Priority:** NORMAL<br>
**Status:** Resolved

Validate the backup and recovery process across the group-b infrastructure and conduct performance testing of the recovery procedure under simulated failure conditions.

Full report: [TICKET-A2T4_Backup_Validation_FINAL.docx](https://github.com/TylorJB/oe2-groupB/blob/main/TICKET-A2T4_Backup_Validation_FINAL.docx)

Simulate Service Failure

The Nagios configuration directory was renamed to force a service failure and observe recovery behaviour:

```
sudo mv /etc/nagios4/conf.d /etc/nagios4/conf.d.broken
sudo systemctl restart nagios4
sudo systemctl status nagios4
```

The service failed as expected, confirming the dependency on the config directory:

```
nagios4.service: Main process exited, code=exited, status=254/n/a
nagios4.service: Failed with result 'exit-code'.
```

Validate Recovery via Backup Restore

An rsync restore test was performed, pulling the Nagios configuration backup from backup-b:

```
sudo rsync -avz /home/backupagent/mgmt-b/nagios/current/conf.d/ group-b@mgmt-b.oe2.org.nz:/tmp/nagios-restore/
```

Restore completed successfully, confirming the backup and recovery pathway functions correctly.


<img width="938" height="524" alt="image" src="https://github.com/user-attachments/assets/83fc7482-967a-4510-8283-94d20a7beef2" />

<img width="932" height="760" alt="image" src="https://github.com/user-attachments/assets/2732b924-64f6-4e71-bc58-e09bf2bd78fd" />

# 114: TICKET: A2T5: SERVER UPTIME & SERVICE CONTINUITY


**Ticket ID:** 114<br>
**Reference:** A2T5<br>
**Priority:** HIGH<br>
**Date Resolved:** 8 June 2026

Investigate and resolve a disk space exhaustion issue on app-b that was threatening server uptime and service continuity for OwnCloud.

Investigation

Assess Disk Usage

The root filesystem was checked and found at full capacity:

```
df -h
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        29G   29G     0 100% /
```

<img width="612" height="220" alt="image" src="https://github.com/user-attachments/assets/0e38e53a-98c4-4722-b3d7-5b70dea64fd8" />

The root filesystem was found at full capacity, 29G used of 29G total.

# Locate the Source

```
ls -lh /var/tmp/diskbomb/ | head -20
```

[SCREENSHOT: directory listing showing dozens of 100MB .bin files]

<img width="557" height="421" alt="image" src="https://github.com/user-attachments/assets/a9f1d4c3-c666-4cfd-aa8c-186690968fc1" />

```
du -sh /var/tmp/diskbomb/
```


<img width="407" height="51" alt="image" src="https://github.com/user-attachments/assets/db4f7a4d-8e10-441d-808c-f0dbb65a3183" />

Approximately 26G of 100MB binary files, all created on 8 June 2026 around 07:05.

# Resolution

The diskbomb directory and its contents were removed to reclaim disk space.

```
df -h /
```

[SCREENSHOT: df -h output after fix showing 2.5G used, 26G available, 9%]

<img width="792" height="262" alt="image" src="https://github.com/user-attachments/assets/9092ee4d-5179-4a7a-8184-f55c31b46fee" />

Disk usage dropped from 100% to 9%, restoring service continuity.

# TICKET-A2T1: Secure OwnCloud with HTTPS (SSL/TLS Encryption)

**Reference:** A2T1<br>
**Priority:** NORMAL<br>
**Status:** Resolved

Task Description

Secure the OwnCloud platform on app-b with HTTPS using SSL/TLS encryption to protect data in transit between clients and the server.

Investigation

Issue Certificate

```
sudo certbot --apache -d owncloud-b.op-bit.nz
```

[SCREENSHOT: certbot output requesting email and registering account]

<img width="707" height="178" alt="image" src="https://github.com/user-attachments/assets/3fdb531e-5640-42c6-a376-289b99f6c470" />

```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/owncloud-b.op-bit.nz/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/owncloud-b.op-bit.nz/privkey.pem
This certificate expires on 2026-09-06.
```

[SCREENSHOT: certbot success output, certificate deployed, HTTPS enabled]

<img width="932" height="418" alt="image" src="https://github.com/user-attachments/assets/08e42573-ff26-496a-98b3-1d8988c8016c" />

## Harden TLS Configuration

The Apache virtual host was updated to disable outdated TLS versions and enforce HSTS:

```
# Disable TLS 1.0 and 1.1
SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
SSLCipherSuite HIGH:!aNULL:!MD5

# HSTS - force HTTPS for 1 year
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```

[SCREENSHOT: owncloud-le-ssl.conf nano view showing full virtual host config]

<img width="871" height="761" alt="image" src="https://github.com/user-attachments/assets/4bf3dc84-2621-4cfb-9b1e-b3f44547e1ac" />

Verify Certificate Chain

```
openssl s_client -connect owncloud-b.op-bit.nz:443 </dev/null
```

[SCREENSHOT: certificate chain output, Verify return code: 0 (ok)]

<img width="885" height="635" alt="image" src="https://github.com/user-attachments/assets/facefa3f-8616-4b75-b04e-b0a14ebae323" />

```
Verify return code: 0 (ok)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
```

## Confirm Auto-Renewal

```
sudo certbot renew --dry-run
```

[SCREENSHOT: certbot dry-run output, all simulated renewals succeeded]

# Resolution

Certificate type: Let's Encrypt<br>
Expires: 2026-09-06<br>
Auto-renewal: Configured by Certbot

[SCREENSHOT: browser showing "Connection is secure" on OwnCloud login pag# Resolution

<img width="797" height="846" alt="image" src="https://github.com/user-attachments/assets/a2d144ef-1ea4-41b7-a379-7f80a21e2311" />


---

Certificate type: Let's Encrypt
Expires: 2026-09-06
Auto-renewal: Already set up by certbot
<img width="707" height="178" alt="image" src="https://github.com/user-attachments/assets/3fdb531e-5640-42c6-a376-289b99f6c470" />


<img width="932" height="418" alt="image" src="https://github.com/user-attachments/assets/08e42573-ff26-496a-98b3-1d8988c8016c" />

<img width="871" height="761" alt="image" src="https://github.com/user-attachments/assets/4bf3dc84-2621-4cfb-9b1e-b3f44547e1ac" />

Verification: OK — certificate is valid and trusted
TLSv1.3 — modern TLS only, 1.0 and 1.1 disabled
Issuer: Let's Encrypt
Expires: Sep 6 2026

<img width="885" height="635" alt="image" src="https://github.com/user-attachments/assets/facefa3f-8616-4b75-b04e-b0a14ebae323" />


<img width="751" height="860" alt="image" src="https://github.com/user-attachments/assets/ff2d3f48-5150-4ece-8c96-09c78c841ebd" />

<img width="938" height="573" alt="image" src="https://github.com/user-attachments/assets/394c6488-6d32-489c-8d05-84a07438d3fd" />

<img width="1032" height="850" alt="image" src="https://github.com/user-attachments/assets/88abe332-3281-4673-aba6-fffbc2fe91ab" />


<img width="515" height="207" alt="image" src="https://github.com/user-attachments/assets/4420ba3f-8528-4664-aec2-f54c0ab2dfff" />
<img width="515" height="207" alt="image" src="https://github.com/user-attachments/assets/6eaddd61-6407-4b36-854b-06e615a72f0e" />

<img width="775" height="301" alt="image" src="https://github.com/user-attachments/assets/bc5062f5-46e3-49dd-9d26-43dcf16d8419" />


<img width="797" height="846" alt="image" src="https://github.com/user-attachments/assets/a2d144ef-1ea4-41b7-a379-7f80a21e2311" />


# TICKET-A2T2: Automate OwnCloud User Account Provisioning via Puppet

The module directory structure
<img width="905" height="122" alt="image" src="https://github.com/user-attachments/assets/cdc1fde7-97f5-4517-bd52-4f5efdfaca2a" />

init.pp

<img width="930" height="122" alt="image" src="https://github.com/user-attachments/assets/671fcd24-eb77-4f21-bb51-4599a21c2e90" />

config.pp

<img width="922" height="947" alt="image" src="https://github.com/user-attachments/assets/a0aee8e0-8df0-4718-b3ab-714a7444e5cd" />

shell script

<img width="1200" height="943" alt="image" src="https://github.com/user-attachments/assets/03eba620-91f7-4c04-be9a-4957db8d4ea5" />

<img width="1485" height="497" alt="image" src="https://github.com/user-attachments/assets/7c33edff-edba-4c1c-a828-e78104e27481" />

All 20 users craeted
<img width="925" height="957" alt="image" src="https://github.com/user-attachments/assets/8937c85e-9160-444f-86d0-325030b9574b" />

# Please help reset my password 

<img width="811" height="103" alt="image" src="https://github.com/user-attachments/assets/13c303b1-6c22-46d2-a72c-d49b24ec617e" />

New password: 
NoLookupHidden495@

<img width="607" height="643" alt="image" src="https://github.com/user-attachments/assets/9869ffbb-c545-4c15-ab1b-62d8ea6d4d35" />

<img width="607" height="643" alt="image" src="https://github.com/user-attachments/assets/63b1c4af-3a8c-40b4-92ee-5fc95d55346b" />

Successfull password Change

<img width="1602" height="597" alt="image" src="https://github.com/user-attachments/assets/4e6c7863-fe72-49f9-bebf-eb0b35901b2c" />

# TICKET-A2T7: Help Recover My Data and Password

CHecking for user: 

<img width="802" height="90" alt="image" src="https://github.com/user-attachments/assets/c80850b3-2c8f-4129-a66f-0db007dcc26b" />

The user directory doesn't even exist yet - OwnCloud only creates it on first login. So ocuser01 has never logged in since we created the account.
This means the data they're claiming to have lost was never on this OwnCloud instance. They may be confusing it with a different system or the data never got migrated over

<img width="803" height="187" alt="image" src="https://github.com/user-attachments/assets/6371e010-0a41-490c-af64-23cea1b18b05" />

<img width="992" height="362" alt="image" src="https://github.com/user-attachments/assets/fa72a6ab-602d-4453-b68c-ac20a4acaaef" />


# TICKET-A2T8: Urgent Data Recovery Request – ownCloud Users

Checking what backup script actually does:

<img width="1096" height="217" alt="image" src="https://github.com/user-attachments/assets/187112a6-2f17-478d-a0bf-e38da0c6e6e2" />

<img width="1108" height="468" alt="image" src="https://github.com/user-attachments/assets/33260810-7b44-4528-bbb4-d884303cb392" />


