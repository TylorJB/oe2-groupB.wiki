# Ticket 1 (Update hostnames) (Lab 1.2b)

This code reads in the user provided name and sets it as the hostname and adds it to the list of hosts as 127.0.1.1.
<img width="578" height="394" alt="image" src="https://github.com/user-attachments/assets/50f07ed6-729e-4a6c-a232-090d17262b0c" />

This image shows the file being uploaded through scp to be run on each vm.
<img width="1054" height="198" alt="image" src="https://github.com/user-attachments/assets/ab811f77-360b-4060-acca-85274d1b4186" />

This image shows the script being successfully run on our management vm.
<img width="582" height="111" alt="image" src="https://github.com/user-attachments/assets/fe599ab9-9007-46bc-9ffa-e69d70b90744" />

This image shows me verifying the host resolution by pinging the hostname and receiving a reply.
<img width="475" height="222" alt="image" src="https://github.com/user-attachments/assets/6310e9fd-7970-40a8-8d2b-a4af8f0c7e05" />

# Ticket 2 (Configuration Setup Management) (Lab 2.2)

This output verifies the version and codename of the management vm.
<img width="559" height="104" alt="image" src="https://github.com/user-attachments/assets/72666545-e213-4fd7-b47a-825fceb47aff" />

This file shows the configure hostnames so the server can resolve the other servers.
<img width="443" height="217" alt="image" src="https://github.com/user-attachments/assets/623142b5-05c4-4270-9fe3-78ffcedc2094" />

This shows the updated hostname and verified hostname

<img width="265" height="79" alt="image" src="https://github.com/user-attachments/assets/dd6f3dda-fa03-42dd-bcd9-c131be45f185" />

These tests prove connectivity between servers.
<img width="1163" height="791" alt="image" src="https://github.com/user-attachments/assets/79203b16-ea2b-425e-99dd-9c19937d30b8" />

(b) Why does Puppet use FQDNs (e.g. mgmt-x.oe2.org.nz) rather than short hostnames
(e.g. mgmt-x) for its TLS certificates? What problem could the short names
cause?
later on if we use an actual url we wont be able to rectify the ip with the short name. we can do this locally because there are no other ip addresses linked to Mgmt-b.

This shows the puppet config of the mgmt server
<img width="634" height="387" alt="image" src="https://github.com/user-attachments/assets/8d335572-6a02-46c5-9905-46d9df187e2c" />

This shows how much memory the server has
<img width="626" height="78" alt="image" src="https://github.com/user-attachments/assets/a40454c8-b3dc-4c0e-8032-d8df272b6c5e" />

This is the puppet server config for the mgmt server
<img width="638" height="390" alt="image" src="https://github.com/user-attachments/assets/5e900d26-a40d-4104-9b83-936a2b1fce83" />

How much RAM does your management server have? What value did you set for -Xmx?
Justify your choice: why should you not simply give Puppet all available RAM?
In total the server has 4GB of ram to use so i set the value to 1 for both options because i did not know if that makes the total ram usage for the server 2 which is the max recommended. even if it means it is only using 1GB that still falls within the recommended requirements for the total amount on the server. it is not a good idea to allocate all the ram to one task because that will leave the rest of the processes no available ram to work with and the server might not even be using all the ram at any given time leading to inefficiency and/or crashes due to not enough available resources.

This shows the creation of the manifest directory and file
<img width="629" height="299" alt="image" src="https://github.com/user-attachments/assets/479aab87-2b44-4536-b0fd-d432aeb4eb13" />

This shows the directory structure of the production environment
<img width="636" height="405" alt="image" src="https://github.com/user-attachments/assets/06675636-d94c-4c49-af1e-b2a3a4dc3a23" />

Run ls -laR /etc/puppetlabs/code/environments/production/ and document the
directory structure. What is the purpose of the environments/production/ path?
What does the word “production” signify in Puppet’s environment model?
I believe this allows the separation of testing and production environments as different softwares might be installed on each such as testing or debugging software on the testing environment.

This shows the puppet server being started and checked
<img width="649" height="506" alt="image" src="https://github.com/user-attachments/assets/e791a025-8939-411d-89e0-d45a7ea4b5e1" />

This shows the puppet being test run and generating its required files
<img width="544" height="195" alt="image" src="https://github.com/user-attachments/assets/5fc39674-141c-49a8-aada-63ef0ab4458d" />

Paste the output of sudo puppet agent –test run on the management server. Identify
and explain:
(a) The line that shows the agent is creating a new SSL key and CSR.
(b) The line showing the certificate was retrieved and trust was established.
(c) The final line showing how many resources were applied and whether any changes were made.
It only says the catalog was applied and not that any changes were actually made nor how many.
Notice: Applied catalog in 0.02 seconds 


This shows me installing the Puppet agent on the database server
<img width="1065" height="1046" alt="image" src="https://github.com/user-attachments/assets/3b8bf86c-d246-4453-a1df-5d832ab1f124" />

This is the configured agent
<img width="693" height="249" alt="image" src="https://github.com/user-attachments/assets/e0140f11-74dd-4b88-bf1d-122df5437a71" />

This is the agent connecting to the puppet server
<img width="1310" height="201" alt="image" src="https://github.com/user-attachments/assets/0415db58-a857-4749-9306-f0dc67f181a7" />

This is the server receiving, and my manual acceptance of the CSR
<img width="2385" height="222" alt="image" src="https://github.com/user-attachments/assets/186b0606-3064-40a0-a85a-b3e5cef4858d" />

This is the agent successfully connecting to the puppet server and installing the catalogue
<img width="1324" height="268" alt="image" src="https://github.com/user-attachments/assets/d74a47ff-5795-45cd-8c28-e08d65f0f4ad" />

This is the status of the agent daemon
<img width="1316" height="384" alt="image" src="https://github.com/user-attachments/assets/5743b60d-27b0-4f1b-b9bd-22f5b6080f48" />

(a) Explain in your own words what happens between the agent generating a private key
and the first successful catalog application. What is the role of the Puppet CA?
The agent generates a key and sends a CSR to the puppet server with the agent's FQDN. The request is then manually or automatically signed, depending on what option the server is configured with. Future interactions are handled with a mutual handshake using the key and FQDN. After the handshake, the puppet server will give the agent server a list of dependencies it will have to install.

(b) Why does Puppet require manual certificate signing by default? What are the risks
of enabling autosigning for all agents (autosign = true in puppet.conf)?
Auto-signing could lead to malicious devices posing as legitimate devices connecting to your server. This in not ideal, which is why a human should manually look over them in order to dictate whether they are real or not.

(c) What command would you run to revoke the certificate of a node that has been
decommissioned? Why is revoking (not just deleting) the certificate important?
sudo /opt/puppetlabs/bin/puppetserver ca revoke --certname db-b.oe2.org.nz
If the certificate is only deleted compared to revoked, it can still be used in the handshake to grant access to the server. If revoked the server will reject the request because it's blacklisted.

This shows all servers are signed
<img width="2407" height="153" alt="image" src="https://github.com/user-attachments/assets/dcf78d2a-d4b5-48df-a300-085ef1ca2c60" />

This shows vim is removed
<img width="865" height="661" alt="image" src="https://github.com/user-attachments/assets/f2cfd5f3-9b74-42d1-add2-3eb29ee3ebe8" />

This shows vim was reinstalled as per the puppet servers manafest
<img width="793" height="211" alt="image" src="https://github.com/user-attachments/assets/82a14174-2753-4d84-8662-ef65c599f221" />

This shows the agent running while all resources were already installed with nothing changed
<img width="778" height="215" alt="image" src="https://github.com/user-attachments/assets/475d1b5e-cd91-407b-ba76-25dd92d9e17b" />

# Ticket 3 (Creating Modules) (Lab 3.1)
This image shows the message of the day being pulled and applied to the app agent
<img width="1096" height="480" alt="image" src="https://github.com/user-attachments/assets/134b3477-dc9e-4ed2-87a8-fea914a63da1" />

# Ticket 4 (Managing MariaDB) (Lab 4.1)

Creating required paths and directories
<img width="864" height="355" alt="image" src="https://github.com/user-attachments/assets/2074b785-ad86-47ad-90b1-78b320244bc0" />

MariaDB init file
<img width="786" height="290" alt="image" src="https://github.com/user-attachments/assets/c49bfae1-3379-4390-8c31-f5580d83e4f9" />

MariaDB install file

<img width="665" height="232" alt="image" src="https://github.com/user-attachments/assets/dbabc161-da52-4e4d-b4d6-d40cd13ff257" />

MariaDB config file
<img width="855" height="274" alt="image" src="https://github.com/user-attachments/assets/2f6d75da-3c73-4b8a-a56f-d3cf3831567a" />

MariaDB service file

<img width="733" height="216" alt="image" src="https://github.com/user-attachments/assets/9910a00f-5a3f-4368-9f2c-9ed2342269d9" />

Downloading the server behavior config file
<img width="1097" height="307" alt="image" src="https://github.com/user-attachments/assets/b3b203ed-0e98-4529-a55c-1243c6eab64d" />

File validation
<img width="1094" height="208" alt="image" src="https://github.com/user-attachments/assets/38be9e35-46e5-4cd1-a591-7a480d37ea4b" />

Added mariadb to the servers requirements 
<img width="701" height="402" alt="image" src="https://github.com/user-attachments/assets/f3caa44a-2a5d-4d6f-88d3-22f28f37d20e" />

pulling catalogue
<img width="1094" height="384" alt="image" src="https://github.com/user-attachments/assets/aab0518f-cadf-4902-8cab-b13074ad8093" />

Verifying mariadb server
<img width="1092" height="514" alt="image" src="https://github.com/user-attachments/assets/3e5c3b6a-e7e7-4c6a-ab80-6ae7166d0693" />

1. What MariaDB version is installed on db-x?
10.11.14
2. What does sudo ss -tlnp | grep mariadb show? On which address and port is
MariaDB listening? Does this match the bind-address in the config?
<img width="870" height="41" alt="image" src="https://github.com/user-attachments/assets/036d954b-b5e6-4f2a-8568-35b5ea7ad56e" />

1. Paste the output of SHOW DATABASES;. What databases are present after a fresh
install? Which of these are system databases and which are potentially unsafe?
<img width="214" height="153" alt="image" src="https://github.com/user-attachments/assets/886f905d-d3be-4ff6-acd2-1541e886b292" />

mysql stores user and permission data
2. Paste the output of the SELECT user, host, plugin... query. How many user accounts exist? Are there any anonymous (”) users?
<img width="380" height="150" alt="image" src="https://github.com/user-attachments/assets/0085f5d5-c986-41a8-b9c6-cefb9755ccb2" />

3. What authentication plugin does the root account use? Why is unix_socket authentication more secure than a password for the root account in this context?
<img width="708" height="120" alt="image" src="https://github.com/user-attachments/assets/5fe2e9fb-0266-4dda-bf2e-033876761aa6" />

Only the root user can run commands.

Restarting the service with puppet
<img width="1060" height="551" alt="image" src="https://github.com/user-attachments/assets/30d7a051-a469-44dd-b87d-3ac784cd313c" />

1. When you stopped the service and ran Puppet, what did the agent output show? Did it restart the service?
<img width="1106" height="554" alt="image" src="https://github.com/user-attachments/assets/10bf1108-c3e9-479c-866f-11b96640bbb5" />

Changed stopped to running
2. When you changed max_connections, did Puppet restore the original value? Paste the relevant agent output lines.
max_connections has been updated to 500

3. Did Puppet restart MariaDB after restoring the config? Which relationship in the
manifests caused this? Trace the chain: config file change → which arrow in init.pp? →
service refresh.
Class['mariadb::config'] ~> Class['mariadb::service']
The file directory refreshed the service.

4. Consider a real-world scenario: a DBA manually increases max_connections to cope
with a load spike at 2 AM. The next Puppet run at 3 AM reverts it. What processes or
Puppet features would you use to prevent this while still managing the config file with
Puppet?
the facts could be stored making a routine to change the max_connections during peak times.

# Ticket 6 (Setting Up Nagios) (Lab 5.1)

Installing puppet nagios core
<img width="868" height="417" alt="image" src="https://github.com/user-attachments/assets/28d7ab4c-3f64-4dbe-89a5-7884eeced8d6" />

Module directory structure
<img width="776" height="213" alt="image" src="https://github.com/user-attachments/assets/924476b8-5c74-4be1-aec3-43f6577893d8" />

Init.pp

<img width="732" height="309" alt="image" src="https://github.com/user-attachments/assets/02100900-5fa4-4063-873e-ab3db0f47980" />

Install.pp
<img width="1089" height="677" alt="image" src="https://github.com/user-attachments/assets/efbe5163-b051-4d97-9e4e-365f32ebede8" />

Including nagios on mgmt node

<img width="388" height="123" alt="image" src="https://github.com/user-attachments/assets/7c94b854-3373-40db-837e-87b060a393c3" />

Add nagios user
<img width="1091" height="152" alt="image" src="https://github.com/user-attachments/assets/9d068fec-32aa-40b5-8b60-5d15919e073d" />

1. Paste the output of id nagios. What UID was assigned? Note that Puppet did not create this user — which command confirms that?
<img width="656" height="37" alt="image" src="https://github.com/user-attachments/assets/e9711720-d3d0-4783-8bd3-90447ffa6358" />

2. Can you access http://<your-server-ip>/nagios4 in a browser? What do you see? (You cannot log in yet — the password file does not exist.)
<img width="520" height="636" alt="image" src="https://github.com/user-attachments/assets/1c276809-97a9-4fd6-b4b5-c511c846f82e" />

3. Was the a2enmod cgi exec resource applied? How can you tell from the agent run output?
The webserver is running but blocked

Added password files to puppet
<img width="867" height="101" alt="image" src="https://github.com/user-attachments/assets/f273e213-bc7c-4b80-9d90-13b518e952b4" />

Verify nagios puppet config
<img width="928" height="629" alt="image" src="https://github.com/user-attachments/assets/ec601fff-7cb4-4f30-877e-b1aa30e24a5a" />

1. Document the output of cat /etc/nagios4/conf.d/ppt_hosts.cfg. What did puppet generate? Does the syntax look like standard Nagios host definition format?
It made a user for the database server
2. Run sudo nagios4 -v /etc/nagios4/nagios.cfg. This validates the Nagios configuration without starting the daemon. Paste the final summary lines. Are there any errors?
3. Why does the conf.d directory have group puppet rather than nagios or www-data?
Who writes files into this directory, and why does that determine the group ownership?

Created and verified htpasswd.users
<img width="877" height="135" alt="image" src="https://github.com/user-attachments/assets/1f8a0aa1-0696-4e04-94c7-1cffa0786328" />

1. Document the output of cat /etc/nagios4/conf.d/ppt_hosts.cfg. What did Puppet generate? Does the syntax look like standard Nagios host definition format?
Puppet generated a host per server
2. Run sudo nagios4 -v /etc/nagios4/nagios.cfg. This validates the Nagios configuration without starting the daemon. Paste the final summary lines. Are there any errors?
Total Warnings: 1
Total Errors:   0

3. Why does the conf.d directory have group puppet rather than nagios or www-data?
Who writes files into this directory, and why does that determine the group ownership?
Puppet writes the files whereas nagios only reads the files.

1. Paste the output of sudo systemctl status nagios4. Is it active (running)?
<img width="1099" height="531" alt="image" src="https://github.com/user-attachments/assets/faa2d0d0-de2b-455f-8190-7d52e6bce446" />
It is active and running
2. Paste the last 10 lines of /var/log/nagios4/nagios.log. Can you find a line indicating Nagios successfully read the configuration and started monitoring?
<img width="1082" height="196" alt="image" src="https://github.com/user-attachments/assets/d180f539-55f7-435c-991b-4048ed9022e0" />
The server has started and has been outputting logs
3. Run the agent a second time. Does anything change? Why should nothing change on a correctly configured system?

# Ticket 7 (Troubleshooting and Securing with HTTPS) (Lab 5.2)

Nagios and apache error logs
<img width="1086" height="453" alt="image" src="https://github.com/user-attachments/assets/c303be25-d5b7-435c-9094-10f25be5a0ae" />

Nagios file permissions
<img width="609" height="253" alt="image" src="https://github.com/user-attachments/assets/e3741756-8b3c-44ae-acd9-5d7db7b66f09" />

States
<img width="1027" height="530" alt="image" src="https://github.com/user-attachments/assets/5af06856-9e66-419b-9ed7-3376e8bd96c1" />

Document the output of ls -la /etc/nagios4/. For each file and directory listed,
identify: who owns it, what group owns it, and what the permissions mean in plain
English.

Does your current sudo puppet agent –test –noop produce any errors? If so, these
must be resolved before proceeding.
no

Apache error log
<img width="1096" height="233" alt="image" src="https://github.com/user-attachments/assets/7b5aac8d-3c51-4e21-a9a5-b91eb843baf9" />

Nagios preflight checks
<img width="888" height="503" alt="image" src="https://github.com/user-attachments/assets/589e5a35-49a8-413b-b6ff-24420cf6b3ab" />

preflight with introduced error
<img width="857" height="318" alt="image" src="https://github.com/user-attachments/assets/c2191e2a-ac55-4adb-b510-f48820eefe52" />

Paste the output of dig group-x.op-bit.nz +short and curl -s ifconfig.me. Do
the IP addresses match?
<img width="444" height="58" alt="image" src="https://github.com/user-attachments/assets/f417e968-9829-49d9-a229-84876b228c9b" />

Automated certificate renewal tests
<img width="976" height="446" alt="image" src="https://github.com/user-attachments/assets/cf5b1746-3286-4cd9-97c9-2e3bebba96c7" />

# Ticket 11 (Metric-Based Monitoring with Prometheus & Grafana) (Lab 10.1)

Download and unpack Prometheus
<img width="1699" height="956" alt="image" src="https://github.com/user-attachments/assets/9fdde7bb-ca9d-4269-b22c-1ca600088c27" />

Prometheus.yml
<img width="737" height="595" alt="image" src="https://github.com/user-attachments/assets/92ff07cf-8dca-4909-9d45-e48b5d95e9ce" />

Install Prometheus as a service
<img width="1064" height="164" alt="image" src="https://github.com/user-attachments/assets/1d3ca563-0ce7-49cc-886d-0c40e617adf5" />

Prometheus unit file
<img width="685" height="364" alt="image" src="https://github.com/user-attachments/assets/689a6006-3788-4012-86f7-e76507bf8769" />

1. Paste the output of systemctl status prometheus. Is Active green and running?
<img width="1698" height="329" alt="image" src="https://github.com/user-attachments/assets/8c16fd81-a06d-47c0-809c-d506a54900ea" />

2. What does the journal line “Server is ready to receive web requests” indicate? Why does Prometheus emit this after the TSDB is loaded?
It indicates that the database is ready to be populated by the servers over an HTTP request.

Prometheus request graph
<img width="1088" height="759" alt="image" src="https://github.com/user-attachments/assets/d7f3f29a-10ee-4fa8-9df8-0be16eb28445" />

Get Prometheus node exporter
<img width="1696" height="630" alt="image" src="https://github.com/user-attachments/assets/a5edae4d-ed99-45c1-9a99-fdf6a3a5b059" />

Copy the binary
<img width="494" height="62" alt="image" src="https://github.com/user-attachments/assets/1d801868-04fa-4fe5-8b15-40e1ccce9f40" />

Create a dedicated user
<img width="1115" height="42" alt="image" src="https://github.com/user-attachments/assets/b25131a2-7812-4d12-bdbf-53f07ae81b3b" />

Allow the port through the firewall
<img width="702" height="62" alt="image" src="https://github.com/user-attachments/assets/88ee6ffe-eb39-4d1d-a4a0-fb4bb6ec24a1" />

Node node-exporter.service file
<img width="412" height="339" alt="image" src="https://github.com/user-attachments/assets/84916b9b-fc4d-4aec-87f8-9bfa787ba747" />

Reload service
<img width="1508" height="479" alt="image" src="https://github.com/user-attachments/assets/a80e16ab-8776-4417-afd6-74ad326ae852" />

Updated prometheus.yml with node_exporter task
<img width="772" height="527" alt="image" src="https://github.com/user-attachments/assets/159d5424-cfcd-4b04-807c-e54af3500f5c" />

New endpoint on Prometheus
<img width="1027" height="464" alt="image" src="https://github.com/user-attachments/assets/6554759c-86a9-4409-8242-a13e5bfdac4b" />

Free disk space, in bytes, per filesystem
<img width="957" height="886" alt="image" src="https://github.com/user-attachments/assets/eee5f900-5664-4823-9c16-56e2ac0813a6" />

1-minute load average
<img width="953" height="761" alt="image" src="https://github.com/user-attachments/assets/9717f813-7a61-48ac-8fa1-be36b287262a" />

How long has the host been up?
<img width="959" height="767" alt="image" src="https://github.com/user-attachments/assets/f13fcf3f-f027-4c06-b87c-dfcd627e1744" />

1. Paste a screenshot of the Targets page showing both jobs as UP
<img width="971" height="487" alt="image" src="https://github.com/user-attachments/assets/7d028a5c-ffcb-4d59-927a-c416caf47c04" />

2. Run node_load1 in the Graph tab and paste a screenshot of the resulting plot. What
Does “load average” actually measure on Linux?
It shows the system's resource demand, with the value 1.0 being at capacity for a single core and anything higher being over capacity.

3. Why does Prometheus separate the exporter from the Prometheus server? What’s
the advantage of putting the metric generation in a separate process?
mainly separation of concerns. If the exporter crashes, the server will keep running.

rule1.yml
<img width="1098" height="613" alt="image" src="https://github.com/user-attachments/assets/d3d07f5c-4986-46af-9f76-52291fcb2891" />

rule2.yml
<img width="1107" height="619" alt="image" src="https://github.com/user-attachments/assets/719c7028-d690-44bf-9305-6af243b12686" />

Lint rule files
<img width="762" height="184" alt="image" src="https://github.com/user-attachments/assets/3a84bbfc-8f2a-46da-8b0f-5e8245a16295" />

Rules uncommented from prometheus.yml file
<img width="551" height="282" alt="image" src="https://github.com/user-attachments/assets/1774f7b4-82de-4183-a87b-1e4ae16bd6a2" />

After matching the names of the files with the names in the prometheus.yml file, the rules now show on the Prometheus alerts dashboard.
<img width="819" height="366" alt="image" src="https://github.com/user-attachments/assets/a2e1d026-d1bb-434b-9c7c-526eddbdbe5e" />

rule pending after stopping node-exporter
<img width="1133" height="347" alt="image" src="https://github.com/user-attachments/assets/e35d9ca1-2c3e-4777-9366-eb9be1cf6376" />

Alert firing after the rule is pending for a minute
<img width="1134" height="357" alt="image" src="https://github.com/user-attachments/assets/02257691-37a5-4718-a9ee-b28b10689e3c" />

1. Take three screenshots of the Alerts page: one with InstanceDown Inactive, one with it Pending, and one with it Firing.
As above
2. What is the purpose of the for: duration? What would happen if you set for: 0s?
If it were at a threshold of 0 seconds, any minor temporary issue or outage would alert the dev team. allowing for time to pass means the issue is persistent and isn't a temporary issue.
3. InstanceDown fires after one minute; HighCPUUsage in the reference examples fires after ten minutes. Why are these durations different? What’s the principle for picking a for: value?
In this instance, high cpu usage may be common for extended durations of time due to processes such as backing up and restoring. But as mentioned before, prolonged durations of this could be evidence of an issue. A reasonable threshold needs to be set, depending on the expected amount of time regular operation may peak this value.

Get grafana
<img width="1133" height="957" alt="image" src="https://github.com/user-attachments/assets/e8936b56-f881-4242-8cbb-00331d5ae704" />

Add grafana repository signing key (needs to be all on one line so it doesnt write the wrong thing)
<img width="693" height="77" alt="image" src="https://github.com/user-attachments/assets/57a7063f-0421-4bd7-8357-77f55c9684ea" />

Add grafana stable repo
<img width="1096" height="95" alt="image" src="https://github.com/user-attachments/assets/af47c1b3-822e-45aa-9a95-d85102ddce93" />

Successfully adding Prometheus API to Grafana
<img width="1108" height="420" alt="image" src="https://github.com/user-attachments/assets/2c634110-a207-4e13-b55a-62ad470744c0" />

1. Paste a screenshot of your imported dashboard.
<img width="1126" height="1253" alt="image" src="https://github.com/user-attachments/assets/b6c19a0d-78ab-4f99-9760-5cacbf06ed3c" />

2. Click into one of the panels (e.g. CPU Busy) and inspect the underlying PromQL query (use the Edit option). Paste the query and explain what each part does.
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle",instance="$node",job="$job"}[$__rate_interval])))

* node_cpu_seconds_total = A counter for how long the cpu is in a certain mode. in this instance its mode is idle.
* rate(node_cpu_seconds_total{mode="idle",instance="$node",job="$job"}[$__rate_interval])) = average time spent idle over the last five minutes.
* avg = averages all cpu cores.
* 1 - avg = flips idle to busy.
* 100 * = converts decimal into percentage.

3. The dashboard says “RootFS Total: 29 GiB” on the example host. What metric and what aggregation produces that number?
node_filesystem_size_bytes
node_filesystem_size_bytes{instance="$node",job="$job",mountpoint="/",fstype!="rootfs"}

