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



| Host | Data Path | Why it Matters | Tag |
|------|-----------|----------------|-----|
| db-b | `/etc/mysql/` | MariaDB tuning and connection config | rsync-safe |
| db-b | `/var/lib/mysql/` | Live database files | needs-special-handling |
| db-b | `/etc/nagios/` | NRPE monitoring agent config | rsync-safe |
| db-b | `/etc/rsyslog.d/` | Custom rsyslog config including puppet-managed rules | rsync-safe |
| db-b | `/etc/puppetlabs/puppet/` | Puppet agent config | rsync-safe |