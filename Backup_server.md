This is the documentation for backing up every server.
## Part 1 - Data Inventory

| Host | Data Path | Why it Matters | Tag |
|------|-----------|----------------|-----|
| mgmt-b | `/etc/puppetlabs/code/` | Source of truth for fleet config | rsync-safe |
| mgmt-b | `/etc/puppetlabs/puppet/` | Puppet agent/server config | rsync-safe |
| mgmt-b | `/etc/nagios4/` | Nagios monitoring config | rsync-safe |
| mgmt-b | `/var/log/remote/` | Centralised logs from all hosts | rsync-safe |
| mgmt-b | `/etc/postfix/` | Mail config for Nagios alerts | rsync-safe |
| mgmt-b | `/etc/apache2/` | Web server config | rsync-safe |
| mgmt-b | `/etc/letsencrypt/` | TLS certificates | rsync-safe |
| mgmt-b | `/etc/rsyslog.d/` | Custom rsyslog rules including puppet-managed and postfix config | rsync-safe |
| db-b | `/etc/mysql/` | MariaDB tuning and connection config | rsync-safe |
| db-b | `/var/lib/mysql/` | Live database files | needs-special-handling |
| db-b | `/etc/nagios/` | NRPE monitoring agent config | rsync-safe |
| db-b | `/etc/rsyslog.d/` | Custom rsyslog config including puppet-managed rules | rsync-safe |
| db-b | `/etc/puppetlabs/puppet/` | Puppet agent config | rsync-safe |
app-b | Apache | /etc/apache2/ | Web server configuration | [rsync-safe]
app-b | OwnCloud | /var/www/owncloud/config/ | OwnCloud application config + DB credentials | [rsync-safe]
app-b | OwnCloud uploads | /var/www/owncloud/data/ | User uploaded files | [needs-special-handling]
app-b | TLS certificates | /etc/ssl/ or /etc/letsencrypt/ | HTTPS certificates and keys | [rsync-safe]
app-b | UFW | /etc/ufw/ | Firewall configuration | [rsync-safe]
app-b | Cron | /etc/cron* | Scheduled automation jobs | [rsync-safe]

</body></html><!--EndFragment-->
</body>
</html>


## Part 2 - Recovery Targets

| Host | Data Path | RPO | RTO | MTD | Justification |
|------|-----------|-----|-----|-----|---------------|
| mgmt-b | `/etc/puppetlabs/code/` | 6h | 30min | 6.5h | Fleet config changes infrequently, Puppet can reapply quickly |
| mgmt-b | `/etc/puppetlabs/puppet/` | 6h | 30min | 6.5h | Agent config rarely changes, quick to restore |
| mgmt-b | `/etc/nagios4/` | 6h | 30min | 6.5h | Monitoring config changes infrequently |
| mgmt-b | `/var/log/remote/` | 6h | 1h | 7h | Audit trail, not time-critical to restore |
| mgmt-b | `/etc/postfix/` | 6h | 30min | 6.5h | Mail config rarely changes |
| mgmt-b | `/etc/apache2/` | 6h | 30min | 6.5h | Web server config rarely changes |
| mgmt-b | `/etc/letsencrypt/` | 6h | 1h | 7h | Certs are critical but change infrequently |
| mgmt-b | `/etc/rsyslog.d/` | 6h | 30min | 6.5h | Custom logging rules rarely change |
| db-b | `/etc/mysql/` | 6h | 30min | 6.5h | DB config rarely changes, quick to restore |
| db-b | `/etc/nagios/` | 6h | 30min | 6.5h | NRPE config rarely changes |
| db-b | `/etc/rsyslog.d/` | 6h | 30min | 6.5h | Custom logging rules rarely change |
| db-b | `/etc/puppetlabs/puppet/` | 6h | 30min | 6.5h | Agent config rarely changes |