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
|app-b | TLS certificates | `/etc/ssl/ or /etc/letsencrypt/` | HTTPS certificates and keys | [rsync-safe]|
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

</body></html><!--EndFragment-->
</body>
</html>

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