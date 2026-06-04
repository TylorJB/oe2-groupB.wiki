This is the documentation for backing up every server.

## Part 1 - Data Inventory

| Host | Service | Data Path | Why it Matters | Tag |
|------|---------|-----------|----------------|-----|
| mgmt-b | Puppet Server | `/etc/puppetlabs/code/` | Source of truth for fleet config | rsync-safe |
| mgmt-b | Puppet Server | `/etc/puppetlabs/puppet/` | Puppet agent/server config | rsync-safe |
| mgmt-b | Nagios | `/etc/nagios4/` | Nagios monitoring config | rsync-safe |
| mgmt-b | Rsyslog | `/var/log/remote/` | Centralised logs from all hosts | rsync-safe |
| mgmt-b | Postfix | `/etc/postfix/` | Mail config for Nagios alerts | rsync-safe |
| mgmt-b | Apache2 | `/etc/apache2/` | Web server config | rsync-safe |
| mgmt-b | Certbot | `/etc/letsencrypt/` | TLS certificates | rsync-safe |
| mgmt-b | Rsyslog | `/etc/rsyslog.d/` | Custom rsyslog rules including puppet-managed and postfix config | rsync-safe |
| db-b | MariaDB | `/etc/mysql/` | MariaDB tuning and connection config | rsync-safe |
| db-b | MariaDB | `/var/lib/mysql/` | Live database files | needs-special-handling |
| db-b | Nagios NRPE | `/etc/nagios/` | NRPE monitoring agent config | rsync-safe |
| db-b | Rsyslog | `/etc/rsyslog.d/` | Custom rsyslog config including puppet-managed rules | rsync-safe |
| db-b | Puppet Agent | `/etc/puppetlabs/puppet/` | Puppet agent config | rsync-safe |
|app-b | Apache | `/etc/apache2/` | Web server configuration | [rsync-safe]|
|app-b | OwnCloud | `/var/www/owncloud/config/` | OwnCloud application config + DB credentials | [rsync-safe]|
|app-b | OwnCloud uploads | `/var/www/owncloud/data/` | User uploaded files | [needs-special-handling]|
|app-b | TLS certificates | `/etc/ssl/` or `/etc/letsencrypt/` | HTTPS certificates and keys | [rsync-safe]|
|app-b | UFW | `/etc/ufw/` | Firewall configuration | [rsync-safe]|
|app-b | Cron | `/etc/cron*` | Scheduled automation jobs | [rsync-safe]|
|backup-b | Prometheus | `/etc/prometheus/` | Prometheus scrape/job configuration | [rsync-safe]|
|backup-b | Prometheus TSDB | `/var/lib/prometheus/` | Historical monitoring data | [needs-special-handling]|
|backup-b | Grafana | `/etc/grafana/` | Grafana configuration | [rsync-safe]|
|backup-b | Grafana database | `/var/lib/grafana/` | Dashboards/users stored in SQLite | [needs-special-handling]|
|backup-b | Puppet | `/etc/puppetlabs/` | Infrastructure configuration management | [rsync-safe]|
|backup-b | NRPE | `/etc/nagios/` or `/etc/nagios/nrpe.d/` | Monitoring agent config | [rsync-safe]|
|backup-b | UFW | `/etc/ufw/` | Firewall rules | [rsync-safe]|
|backup-b | SSH | `/etc/ssh/` | SSH server configuration | [rsync-safe]|
|backup-b | Backup storage | `/home/backup/` | Central backup snapshots | [rsync-safe]|


## Part 2 - Recovery Targets

| Host | Service | Data Path | RPO | RTO | MTD | Justification |
|------|---------|-----------|-----|-----|-----|---------------|
| mgmt-b | Puppet Server | `/etc/puppetlabs/code/` | 6h | 30min | 6.5h | Fleet config changes infrequently, Puppet can reapply quickly |
| mgmt-b | Puppet Server | `/etc/puppetlabs/puppet/` | 6h | 30min | 6.5h | Agent config rarely changes, quick to restore |
| mgmt-b | Nagios | `/etc/nagios4/` | 6h | 30min | 6.5h | Monitoring config changes infrequently |
| mgmt-b | Rsyslog | `/var/log/remote/` | 6h | 1h | 7h | Audit trail, not time-critical to restore |
| mgmt-b | Postfix | `/etc/postfix/` | 6h | 30min | 6.5h | Mail config rarely changes |
| mgmt-b | Apache2 | `/etc/apache2/` | 6h | 30min | 6.5h | Web server config rarely changes |
| mgmt-b | Certbot | `/etc/letsencrypt/` | 6h | 1h | 7h | Certs are critical but change infrequently |
| mgmt-b | Rsyslog | `/etc/rsyslog.d/` | 6h | 30min | 6.5h | Custom logging rules rarely change |
| db-b | MariaDB | `/etc/mysql/` | 6h | 30min | 6.5h | DB config rarely changes, quick to restore |
| db-b | Nagios NRPE | `/etc/nagios/` | 6h | 30min | 6.5h | NRPE config rarely changes |
| db-b | Rsyslog | `/etc/rsyslog.d/` | 6h | 30min | 6.5h | Custom logging rules rarely change |
| db-b | Puppet Agent | `/etc/puppetlabs/puppet/` | 6h | 30min | 6.5h | Agent config rarely changes |
|app-b | Apache | `/etc/apache2/` | 6 hours | 30 minutes | 6.5 hours | Web config changes infrequently.|
|app-b | OwnCloud Config | `/var/www/owncloud/config/` | 4 hours | 45 minutes | 4.75 hours | Required for OwnCloud operation.|
|app-b | OwnCloud Uploads | `/var/www/owncloud/data/` | 1 hour | 2 hours | 3 hours | Contains important user files.|
|app-b | TLS Certificates | `/etc/ssl/ or /etc/letsencrypt/` | 24 hours | 20 minutes | 24.3 hours | Certificates rarely change.|
|app-b | Firewall Config | `/etc/ufw/` | 12 hours | 15 minutes | 12.25 hours | Security rules are important.|
|app-b | Cron Jobs | `/etc/cron*` | 12 hours | 20 minutes | 12.3 hours | Scheduled tasks support operations.|
|backup-b | Prometheus Config | `/etc/prometheus/` | 6 hours | 30 minutes | 6.5 hours | Needed for monitoring setup.|
|backup-b | Prometheus TSDB | `/var/lib/prometheus/` | 2 hours | 3 hours | 5 hours | Stores monitoring history.|
|backup-b | Grafana Config | `/etc/grafana/` | 6 hours | 30 minutes | 6.5 hours | Required for dashboard setup.|
|backup-b | Grafana Database | `/var/lib/grafana/` | 2 hours | 2 hours | 4 hours | Stores dashboards and users.|
|backup-b | Puppet Config | `/etc/puppetlabs/` | 4 hours | 1 hour | 5 hours | Manages infrastructure configs.|
|backup-b | NRPE Config | `/etc/nagios/` or `/etc/nagios/nrpe.d/` | 12 hours | 30 minutes | 12.5 hours | Needed for monitoring agents.|
|backup-b | SSH Config | `/etc/ssh/` | 24 hours | 20 minutes | 24.3 hours | SSH settings rarely change.|
|backup-b | Firewall Config | `/etc/ufw/` | 12 hours | 15 minutes | 12.25 hours | Protects network access.|
|backup-b | Backup Storage | `/home/backup/` | 1 hour | 4 hours | 5 hours | Critical for disaster recovery.|

## Part 3 - Set Up backup-x and SSH Keys
backup-x 

<img width="1005" height="161" alt="image" src="https://github.com/user-attachments/assets/81e80b03-7869-474d-b5e8-93330e1bcab8" />

<img width="655" height="116" alt="image" src="https://github.com/user-attachments/assets/6b95d40d-84f0-4a3c-a794-089d813cfe17" />

SSH keys

|Server|Key|
|------|---|
|Management|AAAAC3NzaC1lZDI1NTE5AAAAIC4rVXTlDH0kqUeKzLNh7TPcej07qY7rBrl6aSmORWtq|
|Database|AAAAC3NzaC1lZDI1NTE5AAAAIIPKuU2zL8TxK7T5mAf8xNnPXu3YJcYog+MHg2qtvqt8|
|App|AAAAC3NzaC1lZDI1NTE5AAAAIPZUIUuX4f7pCkzmNG3zy+PAZq6HHDd5IckUbfY+n42/|
|Backup|AAAAC3NzaC1lZDI1NTE5AAAAIPmuzR2zWLwnSUX7N+5S3ABFqlMjhwmhmVt2VmDIce+K|

<img width="1887" height="78" alt="image" src="https://github.com/user-attachments/assets/8a3fc764-818b-4aa8-bfad-9b96b965a6c9" />

<img width="1139" height="377" alt="image" src="https://github.com/user-attachments/assets/a3e76b87-7274-461e-88f6-ba72b42e1253" />

## Part 4 Evidence

 Wrapper Script - rsync-to-backup.sh
```bash
#!/bin/bash
# rsync-to-backup.sh - pushes a backup job to backup-b
# Usage: rsync-to-backup.sh JOB_NAME SOURCE_PATH [MORE_SOURCE_PATHS...]
BACKUP_HOST="backupagent@backup-b"
BACKUP_KEY="/root/.ssh/id_ed25519_backup"
EXCLUDE_FILE="/usr/local/lib/backup/exclude.list"
HOSTNAME=$(hostname)
JOB_NAME="$1"
shift
SOURCES="$@"
TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
DEST="/home/backupagent/${HOSTNAME}/${JOB_NAME}/${TIMESTAMP}"
LINK="/home/backupagent/${HOSTNAME}/${JOB_NAME}/current"
rsync -avz --delete --numeric-ids \
  --exclude-from="$EXCLUDE_FILE" \
  --link-dest="${LINK}" \
  -e "ssh -i $BACKUP_KEY" \
  $SOURCES \
  ${BACKUP_HOST}:${DEST}/
RSYNC_EXIT=$?
ssh -i $BACKUP_KEY ${BACKUP_HOST} "ln -snf ${TIMESTAMP} /home/backupagent/${HOSTNAME}/${JOB_NAME}/current"
if [ $RSYNC_EXIT -eq 0 ]; then
  logger -t backup "SUCCESS: $HOSTNAME $JOB_NAME -> $DEST"
else
  logger -t backup "FAILED: $HOSTNAME $JOB_NAME exit code $RSYNC_EXIT"
fi
exit $RSYNC_EXIT
```

Snapshot Evidence - mgmt-b puppet job
```
2026-05-27_22-38-39  (first run)
2026-05-27_22-38-44  (second run)
current -> 2026-05-27_22-38-44
```

Why is the second snapshot smaller?
The second snapshot uses --link-dest to hard-link unchanged files from the previous snapshot instead of copying them, so only changed files consume new disk space.

# rsync-to-backup.sh

Purpose

This script is a reusable backup wrapper that performs snapshot-style backups using `rsync` and `--link-dest`. It copies files from a source host to the backup server while creating timestamped snapshots and maintaining a `current` symlink to the latest successful backup.

Usage

```bash
rsync-to-backup.sh JOB_NAME SOURCE_PATH [MORE_SOURCE_PATHS...]
```

Example

```bash
rsync-to-backup.sh prometheus /usr/local/bin/prometheus/
```

Script

```bash
#!/bin/bash
# rsync-to-backup.sh - pushes a backup job to backup-b
# Usage: rsync-to-backup.sh JOB_NAME SOURCE_PATH [MORE_SOURCE_PATHS...]

BACKUP_HOST="backupagent@backup-b"
BACKUP_KEY="/root/.ssh/id_ed25519_backup"
EXCLUDE_FILE="/usr/local/lib/backup/exclude.list"
HOSTNAME=$(hostname)
JOB_NAME="$1"
shift
SOURCES="$@"

Timestamp for this run
TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
DEST="/home/backupagent/${HOSTNAME}/${JOB_NAME}/${TIMESTAMP}"
LINK="/home/backupagent/${HOSTNAME}/${JOB_NAME}/current"

Run rsync with link-dest pointing to current symlink
rsync -avz --delete --numeric-ids \
  --exclude-from="$EXCLUDE_FILE" \
  --link-dest="${LINK}" \
  -e "ssh -i $BACKUP_KEY" \
  $SOURCES \
  ${BACKUP_HOST}:${DEST}/

RSYNC_EXIT=$?

Update current symlink on backup-b
ssh -i $BACKUP_KEY ${BACKUP_HOST} \
  "ln -snf ${TIMESTAMP} /home/backupagent/${HOSTNAME}/${JOB_NAME}/current"

Log result
if [ $RSYNC_EXIT -eq 0 ]; then
  logger -t backup "SUCCESS: $HOSTNAME $JOB_NAME -> $DEST"
else
  logger -t backup "FAILED: $HOSTNAME $JOB_NAME exit code $RSYNC_EXIT"
fi

exit $RSYNC_EXIT
```

How It Works

1. Generates a timestamp for the current backup run.
2. Creates a destination directory structure on the backup server:

```text
/home/backupagent/<hostname>/<job-name>/<timestamp>/
```

3. Runs `rsync` over SSH using a dedicated backup key.
4. Uses `--link-dest` to hard-link unchanged files from the previous snapshot.
5. Updates the `current` symlink to point to the newest snapshot.
6. Records success or failure using `logger`.
7. Returns the same exit code as `rsync`.

Snapshot Retention

The script uses `--link-dest` to create snapshot-style backups.

Example:

```text
/home/backupagent/backup-b/prometheus/
├── 2026-05-28_01-43-30
├── 2026-05-28_01-51-20
└── current -> 2026-05-28_01-51-20
```

Unchanged files are hard-linked from the previous snapshot rather than copied again. This allows each snapshot to appear as a complete backup while consuming only the disk space required for changed files.

## Part 5 

init.pp

class backup (
  String $role,
  Integer $cron_minute_offset = 0,
) {
  include backup::common
  case $role {
    'mgmt': {
      include backup::mgmt
    }
    'db': {
      include backup::db
    }
    'app': {
      include backup::app
    }
    'monitoring': {
      include backup::monitoring
    }
    default: {
      fail("Unknown backup role: ${role}")
    }
  }
}

sudo crontab -l on mgmt-b

#HEADER: This file was autogenerated at 2026-05-29 12:14:41 +0000 by puppet.
#HEADER: While it can still be managed manually, it is definitely not recommended.
#HEADER: Note particularly that the comments starting with 'Puppet Name' should
#HEADER: not be deleted, as doing so could cause duplicate cron jobs.
#Puppet Name: backup-mgmt-b
0 0,6,12,18 * * * /usr/local/bin/backup-mgmt-b.sh

## Backing up SQL

Add a mysqldump command to backup-db-b.sh so the database gets dumped to a file before rsync picks it up.

cat /usr/local/bin/backup-db-b.sh: 

#!/bin/bash
#backup-db-b.sh - backup driver for db-b
WRAPPER=/usr/local/lib/backup/rsync-to-backup.sh
#dump all databases to file first
mysqldump --all-databases --add-drop-table | tee /var/backups/db-backup.sql > /dev/null
#mariadb config
"$WRAPPER" mariadb-config /etc/mysql/
#database dump
"$WRAPPER" db-dump /var/backups/
#custom rsyslog rules
"$WRAPPER" rsyslog /etc/rsyslog.d/

ls -lh /var/backups/db-backup.sql

-rw-r--r-- 1 root root 2.4M May 29 12:44 /var/backups/db-backup.sql

## Restore Procedures — db-b

Restore MariaDB config

bashsudo rsync -av -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backupagent@backup-b.oe2.org.nz:/home/backupagent/db-b/mariadb-config/current/ \
  /etc/mysql/

Restore database from dump

#Step 1 — pull the dump file from backup-b
sudo rsync -av -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backupagent@backup-b.oe2.org.nz:/home/backupagent/db-b/db-dump/current/db-backup.sql \
  /var/backups/db-backup.sql

#Step 2 — load it into MariaDB
sudo mysql < /var/backups/db-backup.sql

Restore rsyslog config

sudo rsync -av -e "ssh -i /root/.ssh/id_ed25519_backup" \
  backupagent@backup-b.oe2.org.nz:/home/backupagent/db-b/rsyslog/current/ \
  /etc/rsyslog.d/

## Ticket Extended Monitoring

Extend Nagios monitoring coverage across all group-b hosts

- Added memory and swap checks via NRPE on db-b, app-b, backup-b
- Added ping/reachability checks across all hosts
- Added HTTP check on app-b and local disk/CPU/user checks on mgmt-b
- Added my-app-servers and my-local-servers hostgroups
- Fixed missing contact_groups on existing NRPE services (disk, load, users, procs)
- Fixed deprecated normal_check_interval/retry_check_interval attributes
- Removed duplicate SSH service definition for db-b
- Updated MariaDB check to use NRPE instead of direct TCP connection
- Fixed Slack notification channel from #team-b to #nagios
- Added contact_groups parameter to monitored_host defined type
- Added check_swap and check_mysql commands to NRPE template
- Validated end-to-end alert flow: detection, notification, Slack delivery

<img width="918" height="431" alt="image" src="https://github.com/user-attachments/assets/0c7ca1e2-3afe-4b48-954e-4c04a211d2f2" />

# Backing up and restoring the database
## Backing up
### Test SQL backup command
1. Backup the existing database to a file
```bash
mysqldump --all-databases --add-drop-table > ~/db-backup.sql
```

2. Confirm the file has correctly backed up the data
```bash
head ~/db-backup.sql
```

### Create cron job for automated backing up
1. Initialize the script
```bash
sudo nano /usr/local/bin/mysql-backup.sh
```

2.  Add code
```bash
#!/bin/bash

BACKUP_HOST="backupagent@backup-b"
BACKUP_KEY="/root/.ssh/id_ed25519_backup"

HOSTNAME=$(hostname)
JOB_NAME="mysql"

TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)

BACKUP_DIR="/var/backups/mysql"
LOCAL_BACKUP="${BACKUP_DIR}/mysql-${TIMESTAMP}.sql"

DEST="/home/backupagent/${HOSTNAME}/${JOB_NAME}/${TIMESTAMP}"
LINK="/home/backupagent/${HOSTNAME}/${JOB_NAME}/current"

mkdir -p "$BACKUP_DIR"

# Create database dump
mysqldump --all-databases --add-drop-table > "$LOCAL_BACKUP"

MYSQL_EXIT=$?

if [ $MYSQL_EXIT -ne 0 ]; then
    logger -t backup "FAILED: MySQL dump failed on $HOSTNAME"
    exit $MYSQL_EXIT
fi

# Send to backup server
rsync -avz --numeric-ids \
    -e "ssh -i $BACKUP_KEY" \
    "$LOCAL_BACKUP" \
    ${BACKUP_HOST}:${DEST}/

RSYNC_EXIT=$?

# Update current symlink
ssh -i $BACKUP_KEY ${BACKUP_HOST} \
    "mkdir -p /home/backupagent/${HOSTNAME}/${JOB_NAME} && \
     ln -snf ${TIMESTAMP} /home/backupagent/${HOSTNAME}/${JOB_NAME}/current"

# Log result
if [ $RSYNC_EXIT -eq 0 ]; then
    logger -t backup "SUCCESS: MySQL backup from $HOSTNAME -> $DEST"
else
    logger -t backup "FAILED: MySQL backup from $HOSTNAME exit code $RSYNC_EXIT"
fi

exit $RSYNC_EXIT
```

## Confirm backup server is receiving backups
```bash
ls ~/db-b/db-dump/current
```