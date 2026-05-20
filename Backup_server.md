This is the documentation for backing up every server.
## Part 1 - Data Inventory

### mgmt-b

| Host | Data Path | Why it Matters | Tag |
|------|-----------|----------------|-----|
| mgmt-b | `/etc/puppetlabs/code/` | Source of truth for fleet config | rsync-safe |
| mgmt-b | `/etc/puppetlabs/puppet/` | Puppet agent/server config | rsync-safe |
| mgmt-b | `/etc/nagios4/` | Nagios monitoring config | rsync-safe |
| mgmt-b | `/var/log/remote/` | Centralised logs from all hosts | rsync-safe |
| mgmt-b | `/etc/postfix/` | Mail config for Nagios alerts | rsync-safe |
| mgmt-b | `/etc/apache2/` | Web server config | rsync-safe |
| mgmt-b | `/etc/letsencrypt/` | TLS certificates | rsync-safe |