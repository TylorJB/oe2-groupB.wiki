Tylor's ticket documentation

# Lab 2.1 (Week 2 ticket 1)
Write the script
Create a simple shell script

<img width="309" height="63" alt="image" src="https://github.com/user-attachments/assets/c0c0fb1e-9405-404a-a837-747ba5abb790" />

Make the ticket executable and test manually

<img width="548" height="72" alt="image" src="https://github.com/user-attachments/assets/bb7a6199-3fa3-4043-9924-b42748f4749c" />

Write the unit file.

<img width="512" height="236" alt="image" src="https://github.com/user-attachments/assets/74c28fba-c092-46b4-960b-a64de3407973" />

Register, start and refresh:

<img width="726" height="288" alt="image" src="https://github.com/user-attachments/assets/b3dba987-db24-47ad-bc46-8614f7bf56da" />

(a) Loaded — what does this line tell you?
disabled — the service is not enabled to start automatically on boot. It won't run unless you manually start it or something else triggers it.

preset: enabled — the system's default policy (the "preset") says this type of service should be enabled by default. However, the preset is just a recommendation/template — it hasn't actually been applied to this service yet, or it was overridden.

(b) Active — what state is the service in and since when?
The script ran and completed successfully

(c) Main PID — what is the process ID of hello.sh?
The name of the running script

(d) The log lines at the bottom — what do they show?
The log lines at the bottom of systemctl status output show the most recent journal entries for that service 

Explore the logs: 

<img width="737" height="230" alt="image" src="https://github.com/user-attachments/assets/4a78e736-23ab-4b7e-8d9b-f3f2ab1490ac" />

(a) What does the SyslogIdentifier= directive in your unit file do? Try changing it
to MyFirstService, reloading, and restarting. What changes in the journal output?

SyslogIdentifier= sets the name/tag that appears in the journal for every log line produced by that service. It's the label systemd uses to identify which service a log entry came from. The only thing that changes is the identifier tag in each log line 

(b) Where is the output of echo in hello.sh being sent? Why does it appear in the
journal even though you did not configure any log file?

The echo command writes to stdout (standard output). When systemd launches a service, it automatically pipes stdout and stderr directly to journald — the logging daemon that's part of systemd.

Control the service: 

Below I am stopping the service, confirming the stoppage, starting it again, enabling an automatic start on every boot, confirming its enabled and worked, then checking what enabling it did in the file system.

<img width="791" height="330" alt="image" src="https://github.com/user-attachments/assets/275c9f54-c381-40d6-bec9-686003132935" />
<img width="683" height="50" alt="image" src="https://github.com/user-attachments/assets/cb802133-6d45-413a-b418-7393468004c6" />

(a) What is the difference between systemctl start and systemctl enable? Can a
service be started but not enabled? Can it be enabled but not currently started? Give
an example of when each situation would occur in practice.

Systemct1 starts the service right now but is only temporary and does not survive reboot. Wheras systemct1 enable configures an auto start on reboot but does not start right now. 
Yes it can be started an not enabled. Example: You're debugging a service and want to test it running without committing it to start on every boot. You run systemctl start hello.service to test it, but leave it disabled so it doesn't run automatically after a reboot. Yes it can be enabled and not be started. Example: You've just installed and enabled a web server like nginx (systemctl enable nginx), but the server hasn't been rebooted yet and you haven't manually started it. It's queued to start on next boot but isn't running right now.


(b) After running systemctl enable hello.service, check what changed on the
filesystem:
What did systemd create, and why?

When you run systemctl enable hello.service, systemd creates a symlink in the appropriate target directory. Systemd uses targets (like multi-user.target) as boot milestones. By placing a symlink to your service inside multi-user.target.wants/, systemd knows to start hello.service automatically whenever that target is reached during boot.

Task B: Creating a Production-Style Service

Create the script /opt/diskmon/diskmon.sh:

<img width="502" height="397" alt="image" src="https://github.com/user-attachments/assets/1bcfaf97-5ba1-4fb3-9e78-90e8cf8be9b9" />

Test the script runs correctly before turning it into a service:

<img width="622" height="165" alt="image" src="https://github.com/user-attachments/assets/21f6b218-ea01-44f2-a4c9-08b2b6fd929d" />

Create a dedicated system user:

<img width="621" height="130" alt="image" src="https://github.com/user-attachments/assets/893a2ade-6d0f-447a-ade2-a365f1b90d2a" />

Create the Environment File 

<img width="510" height="123" alt="image" src="https://github.com/user-attachments/assets/8db6636e-361b-4ca7-a1e3-885b2d459672" />

Write the Production Unit File:

<img width="512" height="564" alt="image" src="https://github.com/user-attachments/assets/f71c0904-8d20-4021-8f41-e7e0796af7db" />

Enable, start and verify the service:

<img width="910" height="462" alt="image" src="https://github.com/user-attachments/assets/059a8174-25a2-4822-b4ec-ca796a4cced0" />

Paste the output of systemctl status diskmon.service here. Identify the following
fields in the output: Loaded, Active, Main PID, CGroup, and the most recent log
lines.

The image is above. 
* Loaded - enabled; enabled
* Active - active( running)
* Main PID - 49754 (diskmon.sh)
* CGroup - /system.slice/diskmon.service
* Log lines - log lines containing backup-b.

Test the restart policy

<img width="942" height="382" alt="image" src="https://github.com/user-attachments/assets/97ae90ec-b947-4f3f-b97c-d54506cd73dd" />


(a) How long did it take for systemd to restart the service after the kill?

10 seconds

(b) What would happen if you changed Restart=on-failure to Restart=always?
When would each be the better choice?

Restart on failure: Service exits with a non-zero exit code, is killed by a signal, or times out. Restart=always: Service stops for any reason — including a clean exit (exit code 0). Restart always would be better, as usually things like databases should always be running.

(c) What is the purpose of RestartSec=10s? Why not set it to 0?

RestartSec=10s tells systemd to wait 10 seconds before attempting to restart the service after it stops.

Mastering journalctl
Working through some exercises.
<img width="919" height="709" alt="image" src="https://github.com/user-attachments/assets/7e85f13c-6770-441d-a688-baa86abf9b5e" />

<img width="916" height="246" alt="image" src="https://github.com/user-attachments/assets/c9f900fa-4b84-4870-9ceb-1dd4f3346954" />


<img width="640" height="46" alt="image" src="https://github.com/user-attachments/assets/e44df194-535f-4527-95fd-5ddd963be968" />

<img width="919" height="663" alt="image" src="https://github.com/user-attachments/assets/b780869b-87b4-4978-bea1-19f6dda65743" />

<img width="816" height="453" alt="image" src="https://github.com/user-attachments/assets/a5373eca-1388-4f4a-80c6-c0d37380c3c7" />


<img width="664" height="68" alt="image" src="https://github.com/user-attachments/assets/3148662c-29ce-45a4-84ae-7a2afd35b15b" />


<img width="463" height="54" alt="image" src="https://github.com/user-attachments/assets/9e95d375-e37e-4b7f-893f-957381566a24" />

(a) How many error-level entries occurred in the last hour on your server? What services
generated them?
(b) Examine the JSON output for one diskmon entry. List five metadata fields besides
the message text that the journal captures automatically.
(c) How many boots does your server’s journal have recorded? How much disk space is
the journal using?

Returning server to baseline.

Stop and diable diskmon
<img width="923" height="290" alt="image" src="https://github.com/user-attachments/assets/b458d7d2-efbf-482e-8f58-3375d19af430" />

Remove the unit files

<img width="491" height="73" alt="image" src="https://github.com/user-attachments/assets/390c6aea-6a42-4083-99cf-13eee27a9b13" />

Remove boot symlinks
<img width="533" height="65" alt="image" src="https://github.com/user-attachments/assets/0096f3d9-10bb-4854-b5ba-3cd555923252" />

<img width="497" height="83" alt="image" src="https://github.com/user-attachments/assets/f674720a-85a9-4a17-9b25-05cb4e4df964" />

Remove scripts, directories and config files.

<img width="795" height="284" alt="image" src="https://github.com/user-attachments/assets/5bf6d526-3c35-4ce6-b27e-0a0e333f423a" />

# Lab 2.2 (sub ticket)
Install the Puppet Agent on the db-b server.

<img width="485" height="218" alt="image" src="https://github.com/user-attachments/assets/08c3185a-50c8-4eec-9e54-c5853adef5a7" />

<img width="532" height="125" alt="image" src="https://github.com/user-attachments/assets/c0e4766a-ed28-441c-9bd1-08beda1c69e0" />

Configue the db-b Agent

<img width="548" height="143" alt="image" src="https://github.com/user-attachments/assets/9b334df6-42f7-4c71-8425-a5ac221cd1b9" />

<img width="908" height="248" alt="image" src="https://github.com/user-attachments/assets/abaae901-9938-4eee-b952-53ca3b5e9087" />

<img width="708" height="254" alt="image" src="https://github.com/user-attachments/assets/0df832e2-a0ac-481a-8e5e-0932a0f2c70d" />

<img width="644" height="365" alt="image" src="https://github.com/user-attachments/assets/6bd8ca80-a9db-4a5d-9fd6-d08766bac6fe" />

<img width="576" height="351" alt="image" src="https://github.com/user-attachments/assets/79da72cc-fa3b-43c7-8050-c2dacdb9d09d" />


# Lab 3.1 ( Creating Modules )

On mgmt-x: confirm Puppet server is running
sudo systemctl status puppetserver | head -5
Confirm the module path exists and is correct
sudo puppet config print modulepath
Confirm site.pp has at least one node definition
sudo cat /etc/puppetlabs/code/environments/production/manifests/site.pp
Paste the output of sudo puppet config print modulepath.
What is the full path where modules should be created?
<img width="919" height="506" alt="image" src="https://github.com/user-attachments/assets/5690350b-165a-4f18-8666-d88f9b7fdd9c" />

Create the module directory structure
Set a variable for the module path so you do not have to retype it:

<img width="819" height="207" alt="image" src="https://github.com/user-attachments/assets/9f2b02ed-3ff0-4a75-89f3-8ae936f8ad85" />


Writing init.pp manifest

<img width="904" height="527" alt="image" src="https://github.com/user-attachments/assets/1c410746-6afb-43a0-abc8-a1a44d815c85" />

In your own words, explain what idempotency means in the context of Puppet.
Why is it important that running puppet agent –test twice in a row does not change
the system on the second run if nothing has changed?
What would a non-idempotent configuration management tool look like in practice?

Copy the sudoers file into the module
Verify the copy succeeded and inspect its permissions

<img width="903" height="576" alt="image" src="https://github.com/user-attachments/assets/67d81e34-df16-4524-a342-98e6fce1b09c" />

set ownership and confirm 

<img width="675" height="228" alt="image" src="https://github.com/user-attachments/assets/e5c6e994-89b3-462f-92d8-e9007df2addd" />

Open site.pp and add include sudo to your db node definition:

<img width="870" height="252" alt="image" src="https://github.com/user-attachments/assets/03d8d62c-c2ce-40d8-adf1-f96950373101" />

triggering a manuel agent run on db-b

<img width="720" height="193" alt="image" src="https://github.com/user-attachments/assets/6fe98a18-a62a-483a-83b5-d076e4f0901b" />

1. Which resources were changed? Which were already in the correct state?
2. Run the agent a second time immediately. What happens? Why?


Linking facter. And running factor commands

<img width="522" height="114" alt="image" src="https://github.com/user-attachments/assets/e71f1008-d261-4024-a858-7461090baf66" />

running factor commands on db-b 

<img width="572" height="244" alt="image" src="https://github.com/user-attachments/assets/dc009f94-e075-425e-af43-8839fb98d5e3" />
Record the values of the following facts from db-x:
networking.hostname
networking.fqdn
networking.ip
os.distro.description
processors.count


Creating motd

<img width="679" height="78" alt="image" src="https://github.com/user-attachments/assets/a826a63b-26b5-44bc-a459-20ac050e45fe" />

createting erb template

<img width="704" height="360" alt="image" src="https://github.com/user-attachments/assets/7189accf-683d-4060-925f-72f810141bb5" />

Create init.pp for the motd module:

<img width="764" height="392" alt="image" src="https://github.com/user-attachments/assets/6e82a3fd-6d7e-4313-91ce-ece76523fd19" />

Apply the motd module to all nodes

<img width="840" height="437" alt="image" src="https://github.com/user-attachments/assets/a35afa95-2962-4199-8646-951825978c8e" />

Add include motd to every node definition in site.pp:

<img width="847" height="223" alt="image" src="https://github.com/user-attachments/assets/068cf325-33af-4a7d-b068-6b1146379f72" />


<img width="906" height="216" alt="image" src="https://github.com/user-attachments/assets/aaf7d82c-3663-44f1-8f84-4583b528b0b2" />


created and including common file

<img width="804" height="391" alt="image" src="https://github.com/user-attachments/assets/c384747c-2a0f-488e-a848-e94a58c68d47" />

<img width="879" height="427" alt="image" src="https://github.com/user-attachments/assets/20435765-926a-4b57-92e0-5d6d077633a8" />


all changes applied in all servers 
Run on backup server 
<img width="918" height="442" alt="image" src="https://github.com/user-attachments/assets/40925094-f731-4107-94a4-ab342c2ae692" />

run o
<img width="657" height="142" alt="image" src="https://github.com/user-attachments/assets/b92a501c-d85a-4770-b152-6eb32ef6f4dd" />

# Lab 4.2
On mgmt-x: confirm Puppet server is healthy. Confirm rsyslog is already installed and running on mgmt-x. 
Set the module path variable. Create the full module directory tree
<img width="920" height="437" alt="image" src="https://github.com/user-attachments/assets/049d8e06-0034-4d4b-be12-b78b56cce6f4" />

On mgmt-x, what is the current rsyslog version?
Is rsyslog already listening on any ports? Run sudo ss -ulnp | grep rsyslog and
paste the output. (Expected: nothing — it does not yet listen for remote logs.)

Write init.pp — the module entry point

<img width="619" height="30" alt="image" src="https://github.com/user-attachments/assets/e6ad8dbc-98a8-4ec9-9d2f-37fd284c549a" />

<img width="830" height="249" alt="image" src="https://github.com/user-attachments/assets/1fd3fffd-fce1-48d8-b7ca-e99007a4c03f" />

Write config.pp

<img width="595" height="26" alt="image" src="https://github.com/user-attachments/assets/4d8287c2-455f-40ca-841c-88ed261d95ad" />


<img width="826" height="755" alt="image" src="https://github.com/user-attachments/assets/698cf9cf-7d0b-460a-9352-39acce0589a6" />

Write service.pp
sudo nano $MODPATH/logging/manifests/service.pp

<img width="599" height="30" alt="image" src="https://github.com/user-attachments/assets/8a3956e8-4d5e-4b54-9f02-8737df5a4350" />

<img width="800" height="221" alt="image" src="https://github.com/user-attachments/assets/b99289d2-f770-4df5-a118-ee6f494c170e" />

Write the rsyslog ERB template

<img width="609" height="37" alt="image" src="https://github.com/user-attachments/assets/310df33f-77e8-4d6f-8a90-c1b3fc5ecb60" />

<img width="840" height="932" alt="image" src="https://github.com/user-attachments/assets/327b5af6-6977-4949-9c0d-3d0e8a5488d6" />

1. Which lines will appear in 90-puppet-managed.conf on mgmt-x that will NOT
appear on db-x?
2. What does the target line in the client block resolve to? The template uses
@log_server, which comes from the $log_server class parameter in config.pp. What
is its default value, and how does /etc/hosts (configured in Lab 2.2) make this short
hostname resolvable without requiring a DNS server?
3. Why is TCP preferred over UDP for log forwarding in a monitoring context? What
happens to UDP log messages if the server is temporarily unavailable?

Add the module to site.pp via the common class
<img width="718" height="204" alt="image" src="https://github.com/user-attachments/assets/484ed758-8196-42a7-8c92-6a350fe5e941" />

Apply to mgmt-x first, then all agents

<img width="939" height="335" alt="image" src="https://github.com/user-attachments/assets/cd045480-ef75-41fc-837a-14cb195f2112" />

<img width="582" height="99" alt="image" src="https://github.com/user-attachments/assets/616c5a68-c8b8-4358-988f-4e0fab056958" />

7: Apply to mgmt-x first, then all agents

<img width="938" height="444" alt="image" src="https://github.com/user-attachments/assets/cc1e0fc8-c784-4ba6-b3bc-511666796e7f" />

<img width="681" height="295" alt="image" src="https://github.com/user-attachments/assets/c434124f-6e10-40c6-a071-cfaacbe60d91" />

<img width="951" height="426" alt="image" src="https://github.com/user-attachments/assets/69a63884-de39-4dc8-9ad2-9aa70dfc2ccd" />

Verify live log forwarding between nodes
testing for a log on db server but permission denied 
<img width="753" height="202" alt="image" src="https://github.com/user-attachments/assets/e448ae2f-88b7-4dba-ab02-4200bfd1dd4d" />

adding permissions 

It worked 
<img width="833" height="104" alt="image" src="https://github.com/user-attachments/assets/4a1caba1-0d35-4ab8-97e7-9789a4539653" />

<img width="820" height="92" alt="image" src="https://github.com/user-attachments/assets/165fdc77-99f1-429c-a210-14e0b5c46382" />

creating logs on db server
<img width="713" height="162" alt="image" src="https://github.com/user-attachments/assets/06ebc47c-ed3b-4d6d-abf3-22b7133b216e" />

Live messages appear on management server
<img width="944" height="265" alt="image" src="https://github.com/user-attachments/assets/5ff81029-531f-4b61-ab8f-368df2db4160" />

inspecting per hostname
<img width="611" height="421" alt="image" src="https://github.com/user-attachments/assets/4e61af9e-b10d-40ea-bc26-dd7b53679795" />

count how many distinct program logs have arrived from each host
<img width="852" height="202" alt="image" src="https://github.com/user-attachments/assets/de982565-ce4d-4e0b-8efe-06e2a82ea3cf" />


Interpreting Aggregated Logs
Show last 5 log entries from across all hosts
<img width="927" height="140" alt="image" src="https://github.com/user-attachments/assets/4de0b673-db8a-4dd8-9d29-26c6a61770db" />

On db-x, manually delete the rsyslog drop-in config:
<img width="841" height="141" alt="image" src="https://github.com/user-attachments/assets/f8d87355-4ade-4f49-afbd-880ac8573698" />

does not appear in management server
<img width="867" height="86" alt="image" src="https://github.com/user-attachments/assets/5261ef59-75f5-47a5-bc82-f0abe03bc2ff" />


forwading is restored
<img width="933" height="389" alt="image" src="https://github.com/user-attachments/assets/19386f17-9545-4775-9dcd-2d48a818f265" />

<img width="899" height="93" alt="image" src="https://github.com/user-attachments/assets/0fa48f04-b86d-48a6-93ef-36615dae081d" />

Logging on app-server is working
<img width="645" height="57" alt="image" src="https://github.com/user-attachments/assets/02ea03e1-4088-4c7f-812e-b9df4e5f1b03" />

# Lab 5.2 
Task 1: Establish a working baseline before making changes

<img width="1170" height="459" alt="image" src="https://github.com/user-attachments/assets/009dd4b7-ce9d-4e69-904f-f56c129b9732" />

<img width="1388" height="266" alt="image" src="https://github.com/user-attachments/assets/23d22136-99dc-4a32-b0d3-0c825d5378b1" />

Document the output of ls-la /etc/nagios4/. For each file and directory listed,
identify: who owns it, what group owns it, and what the permissions mean in plain
English.
Does your current sudo puppet agent–test–noop produce any errors? If so, these
must be resolved before proceeding.

<img width="991" height="256" alt="image" src="https://github.com/user-attachments/assets/51e39c83-336d-4b27-8832-5516ac3107ad" />

Fortigate bloking 

<img width="1607" height="770" alt="image" src="https://github.com/user-attachments/assets/dfe17348-9e41-4c0c-ad43-a5f96603f8f0" />

<img width="1902" height="559" alt="image" src="https://github.com/user-attachments/assets/3ef9827c-bd5d-463a-b4d0-012291d7ceae" />

Cause A: IP access restriction
<img width="1299" height="913" alt="image" src="https://github.com/user-attachments/assets/233b77b4-3fd8-472d-b999-f21a1f852b34" />

Restrict Command Execution to Authenticated Users

<img width="728" height="302" alt="image" src="https://github.com/user-attachments/assets/b8b102ed-3759-4ac1-bb9f-322d8067a264" />

Enable Nagios Internal Authentication

<img width="942" height="548" alt="image" src="https://github.com/user-attachments/assets/c1c0d527-67c3-422a-8bdd-e812c76dbe1e" />

Created admin user for nagios

<img width="1033" height="145" alt="image" src="https://github.com/user-attachments/assets/c3543cae-25d3-4e06-95fe-4f8f928083a6" />

permission error
<img width="1143" height="282" alt="image" src="https://github.com/user-attachments/assets/5aef1fa6-4562-400a-bf0d-a517c9d894b0" />

Adding ssh to nagios
<img width="1160" height="683" alt="image" src="https://github.com/user-attachments/assets/3de48ac1-4ef4-4d16-a5b4-55f690d47dae" />


<img width="1555" height="221" alt="image" src="https://github.com/user-attachments/assets/cd183b1c-ba4e-4536-9daa-47a7cb4e1a43" />

<img width="1462" height="480" alt="image" src="https://github.com/user-attachments/assets/68d8224e-1c63-4f6d-b326-2866af048dbd" />


<img width="1194" height="80" alt="image" src="https://github.com/user-attachments/assets/338778d1-ef7b-4e56-8cd3-bdc7f91b8c07" />

1. Stop SSH on db-x (sudo systemctl stop ssh), wait 2–3 minutes, then check the
Nagios web interface. What status does the SSH check show? Paste the relevant Nagios
log line from /var/log/nagios4/nagios.log.
2. Restart SSH on db-x and watch the log for the recovery notification. How many check
cycles does it take before the status returns to OK? What does max_check_attempts
=> 3 have to do with this?

Task 3: Verify your group domain resolves to your server
Replace group-x with your actual group letter (a, b, c, d, or e)

<img width="932" height="534" alt="image" src="https://github.com/user-attachments/assets/423572ac-8461-439f-bd66-34ed1a70b2cd" />

Task4:ConfigureApachewithyourgroupServerName

<img width="915" height="228" alt="image" src="https://github.com/user-attachments/assets/f89f1ad6-ebc6-4093-b85b-229507516951" />

# Lab 6.1 (Week 6.1)
COmplete the host inventory
Task 1: Verify current host state 

MODPATH="/etc/puppetlabs/code/modules"
What nagios_host resources are already in config.pp?
grep-A6 "nagios_host" $MODPATH/nagios/manifests/config.pp

<img width="936" height="595" alt="image" src="https://github.com/user-attachments/assets/7fc692d8-23a4-4515-9657-04a16a8202a7" />


What has Puppet already written to the hosts file?
cat /etc/nagios4/conf.d/ppt_hosts.cfg | grep "^define host" | head-10

<img width="920" height="89" alt="image" src="https://github.com/user-attachments/assets/42a22e17-a17c-4a7c-9b8b-2b0dfde0f8dd" />


How many hosts does Nagios currently know about?

sudo nagios4-v /etc/nagios4/nagios.cfg 2>&1 | grep "hosts defined"

<img width="931" height="298" alt="image" src="https://github.com/user-attachments/assets/2c3bf169-1011-436c-97e0-9fe90317f7aa" />


How many hosts are currently defined? List their names: Which hosts are missing from
Nagios monitoring?
db-b.oe2.org.nz
mgmt-b.oe2.org.nz

Task 2: Add all four hosts to config.pp

<img width="932" height="632" alt="image" src="https://github.com/user-attachments/assets/aa42dae1-8bdf-407c-ad78-be77f41fab59" />


Task3:RefactorwithaPuppetdefinedtype

sudo nano $MODPATH/nagios/manifests/monitored_host.pp
<img width="942" height="546" alt="image" src="https://github.com/user-attachments/assets/d0112f9e-d3ea-4f8f-9c8d-e8ee93318d2c" />

<img width="946" height="153" alt="image" src="https://github.com/user-attachments/assets/eeca7215-32a6-450e-a7da-5ae9e5e85503" />

Apply and verify:
<img width="1796" height="534" alt="image" src="https://github.com/user-attachments/assets/6fd6b60f-2d78-4082-a049-59326940f62f" />

<img width="957" height="214" alt="image" src="https://github.com/user-attachments/assets/85a5b57c-f908-49cb-b15e-1406813d9018" />

<img width="1261" height="928" alt="image" src="https://github.com/user-attachments/assets/8f20ad0f-d24f-4906-a063-5dd863e006fc" />

1. Document the output of sudo nagios4-v ...| grep “hosts defined”. How
many hosts does Nagios now know about?
All 5 hosts checked and the main 4 is there as well

2. If you needed to change notification_interval to 15 minutes for all hosts, how
manyfiles do you edit with the defined type approach vs the original four-block approach?

Just update notification_interval once in monitored_host.pp and it applies to all hosts.
1 file but 4 edits — you'd have to change it in each nagios_host block individually in config.pp.

Part 2: Host Groups

Task 4: Define host groups in config.pp

<img width="1611" height="665" alt="image" src="https://github.com/user-attachments/assets/3419d99a-9c68-4678-a1a8-9b03066d5d95" />

<img width="1297" height="511" alt="image" src="https://github.com/user-attachments/assets/213fc302-b3c5-4e26-bd25-d3c531dd596b" />

<img width="1328" height="487" alt="image" src="https://github.com/user-attachments/assets/22ea1837-2e6b-4e87-8fdf-e058861a2374" />

<img width="1208" height="141" alt="image" src="https://github.com/user-attachments/assets/d7a2f185-7b7b-4cdc-9708-c7d709d958bf" />

 Does the Nagios-generated syntax
match what you specified in Puppet? What is the difference between the Puppet DSL
representation and the Nagios configuration file syntax?

The difference is just syntax format:

Puppet DSL uses => assignment inside { } blocks with a resource title as the key
Nagios config uses plain key value pairs (no =>, no commas) inside define hostgroup { } blocks

Part 3: Service Checks

Task 5: Pre-test all check plugins before declaring them in Puppet

Test SSH check against each host
sudo-u nagios /usr/lib/nagios/plugins/check_ssh db-x.oe2.org.nz
sudo-u nagios /usr/lib/nagios/plugins/check_ssh app-x.oe2.org.nz
sudo-u nagios /usr/lib/nagios/plugins/check_ssh backup-x.oe2.org.nz

<img width="927" height="284" alt="image" src="https://github.com/user-attachments/assets/a33ed735-c372-40c5-9b9a-3d2cbb0915d6" />


Test TCP port check for MariaDB (port 3306)
sudo-u nagios /usr/lib/nagios/plugins/check_tcp-H db-x.oe2.org.nz-p 3306

Error. Cant connect remotely
<img width="945" height="119" alt="image" src="https://github.com/user-attachments/assets/caf0e1d6-8390-4a46-8679-be76117232fd" />


<img width="932" height="113" alt="image" src="https://github.com/user-attachments/assets/21877de6-e384-46fc-8b0f-4e1dc5e9ef6e" />


Test HTTP check against the Nagios web interface on mgmt-x
sudo-u nagios /usr/lib/nagios/plugins/check_http \-H mgmt-x.oe2.org.nz-u /nagios4/-S-p 443

<img width="941" height="117" alt="image" src="https://github.com/user-attachments/assets/7af86c61-4aac-4878-aa2e-b4d587163080" />




Test the MariaDB-specific plugin (requires credentials-- see below)
sudo-u nagios /usr/lib/nagios/plugins/check_mysql \--help | head-20

<img width="897" height="515" alt="image" src="https://github.com/user-attachments/assets/494a4cb2-d561-426b-aa24-f469c0963df1" />

Task 6: Define the SSH service check

# Lab 7.2 Remote Nagios Checks via Puppet
Task 1: Identify the correct disk device on each agent node

<img width="911" height="353" alt="image" src="https://github.com/user-attachments/assets/d7298f84-7868-4c2c-89a3-fa477dba7d49" />

Task2:Create the nrpe module directory structure

<img width="900" height="169" alt="image" src="https://github.com/user-attachments/assets/3c7c51bf-b1a5-4fd1-a216-d31f030a40f0" />

Task 3: Write the install class

<img width="898" height="487" alt="image" src="https://github.com/user-attachments/assets/310fae1c-32db-42fd-9bb8-537ebacf0d38" />

Task 4:Create the NRPE ERB configuration template
Step1:Downloadthebaseconfigurationfile

<img width="933" height="824" alt="image" src="https://github.com/user-attachments/assets/70618f03-3592-40db-9931-db09b1380187" />

Step 2: Inspect the base file before modifying it

<img width="939" height="770" alt="image" src="https://github.com/user-attachments/assets/15d383f7-509e-4a89-a525-d883b6b3c7de" />

Step 3: Copy the file into the module and convert it to a template
done

Step 4: Validate your template

<img width="945" height="786" alt="image" src="https://github.com/user-attachments/assets/e8439a8d-b227-4c2b-b2fc-39485fe3c04a" />

Task 5: Write the config class

<img width="870" height="575" alt="image" src="https://github.com/user-attachments/assets/64447c34-7885-4f81-8a18-7e5288b6a63f" />

Task 6:Write the service class

<img width="805" height="317" alt="image" src="https://github.com/user-attachments/assets/97bec7ce-f409-4132-9ff1-858a3e47c72e" />


Task 7: Write init.pp

<img width="884" height="396" alt="image" src="https://github.com/user-attachments/assets/156569b1-3a2b-4302-91d1-6b248b6ad83c" />

Task 8: Apply the nrpe module to the agent nodes

<img width="920" height="626" alt="image" src="https://github.com/user-attachments/assets/a715aca9-a0b2-4016-9fed-250de67dd382" />

 Part 2:Test NRPE Connectivity Before Configuring Nagios

<img width="938" height="731" alt="image" src="https://github.com/user-attachments/assets/a5c67243-f072-42da-acd4-bd0f41bc558c" />

Task 10: Test each NRPE command from mgmt-b

<img width="937" height="452" alt="image" src="https://github.com/user-attachments/assets/b48a463d-d152-47aa-ac12-bebf3115f955" />

 Part 3: Add NRPE Service Checks to the Nagios Module

Task 11: Add the NRPE host group and service checks to config.pp

<img width="1500" height="791" alt="image" src="https://github.com/user-attachments/assets/0dd33c88-e12f-42a9-a29b-095d1764abdd" />

<img width="940" height="720" alt="image" src="https://github.com/user-attachments/assets/bb20bc94-bb55-4faf-8b20-6f060e87e332" />

<img width="850" height="797" alt="image" src="https://github.com/user-attachments/assets/0104940f-75ae-4300-b42c-55e8bdfafd40" />

Task 12: Apply and validate the full Nagios configuration

<img width="940" height="925" alt="image" src="https://github.com/user-attachments/assets/d5945fe5-a8a4-4071-902b-a9b53394adf1" />

# Lab 9.1 ( Nagios notfications via slack )

Part 1: Prepare the Slack Plugin

Task 1: Set up the Slack plugin on the Nagios server

<img width="926" height="505" alt="image" src="https://github.com/user-attachments/assets/caa1c7ac-0be1-4720-ac62-43ba1b17cd9e" />

Task 2: Configure the plugin with the workspace credentials

<img width="933" height="696" alt="image" src="https://github.com/user-attachments/assets/2827bc01-015c-498d-9370-fae89f764ffd" />

Task 3: Test the plugin manually before deploying via Puppet

First install the required Perl dependencies on mgmt-x:
<img width="924" height="630" alt="image" src="https://github.com/user-attachments/assets/e3b05013-4cff-4e3d-9b2c-fada8f78ea63" />

Now run a manual test

<img width="915" height="129" alt="image" src="https://github.com/user-attachments/assets/63293b58-89b6-45ce-ab0e-5481e0e61eb7" />

<img width="944" height="708" alt="image" src="https://github.com/user-attachments/assets/aea50779-1ad9-46dd-bf6f-fa1249ecb7c2" />

<img width="555" height="157" alt="image" src="https://github.com/user-attachments/assets/8c4fae81-a808-41cf-a5ba-136a0832849b" />


Part 2: Build the Puppet Slack Module

Task 4: Create the module directory structure

<img width="740" height="160" alt="image" src="https://github.com/user-attachments/assets/2c615372-8d16-4929-975e-f195f67395e4" />

Task 5: Place the configured plug in file in the module

<img width="928" height="102" alt="image" src="https://github.com/user-attachments/assets/3766f59c-6f02-4e25-9e8b-36d7709dc096" />

Task 6: Write install.pp

<img width="871" height="529" alt="image" src="https://github.com/user-attachments/assets/7f4d9f90-6255-4b24-b8aa-cd0007b8af4f" />

Task 7: Write config.pp — the Nagios command definitions

<img width="798" height="427" alt="image" src="https://github.com/user-attachments/assets/0b90aba3-9046-4973-ae4c-e21cc2aa0072" />

Task 8: Create the ERB template for command definitions

<img width="935" height="404" alt="image" src="https://github.com/user-attachments/assets/059a52b0-0dba-4aa2-99da-ae13a5a434ec" />

<img width="764" height="103" alt="image" src="https://github.com/user-attachments/assets/bc1999ef-964f-477c-8092-490cb891f887" />

Task 9: Write init.pp

<img width="800" height="295" alt="image" src="https://github.com/user-attachments/assets/dfa9540e-560e-47ee-96c1-85e6db4d699e" />

Task 10:Apply the nagios_slack module to mgmt-b

added slack to site.pp

<img width="822" height="562" alt="image" src="https://github.com/user-attachments/assets/7dcc1379-70bd-47a3-aaa9-79a1f60274c2" />

<img width="930" height="521" alt="image" src="https://github.com/user-attachments/assets/1566fb5f-74ee-4090-ba3a-565c73398adb" />

 Part 3: Create the Slack Contact in Nagios

Task 11:Add nagios_contact and nagios_contact group to nagios/config.pp

<img width="851" height="887" alt="image" src="https://github.com/user-attachments/assets/05960b6b-e91d-4121-8ab7-a54be96a9946" />

Task 12: Update service resources to use slack group

<img width="930" height="526" alt="image" src="https://github.com/user-attachments/assets/e7865c87-010a-475c-a3ef-e39f79449877" />

 Part 4: Test the Notifications End-to-End

Task 13: Verify the plugin works from the nagios user’s context

<img width="490" height="193" alt="image" src="https://github.com/user-attachments/assets/14e845c3-ca8d-4b37-8663-a4ad526588c6" />


<img width="933" height="923" alt="image" src="https://github.com/user-attachments/assets/79f0ab93-2427-4550-aa36-014d2ca1a897" />


Task 14: Trigger a real Nagios notification by forcing a check failure

Lab 10

# Lab 12.1

<img width="922" height="860" alt="image" src="https://github.com/user-attachments/assets/7ec39c36-6a0d-4b2a-b4d9-08c69bbe2c70" />

<img width="801" height="542" alt="image" src="https://github.com/user-attachments/assets/d36cc42b-337c-4e52-9d60-ac374ea87d8c" />

<img width="941" height="748" alt="image" src="https://github.com/user-attachments/assets/e4e236d3-8cd7-4fba-9bbb-4024e94ce37d" />


<img width="732" height="727" alt="image" src="https://github.com/user-attachments/assets/60eb15e3-28e1-43a3-95e9-49c5bf04b769" />


<img width="496" height="242" alt="image" src="https://github.com/user-attachments/assets/90ca16ea-e64d-4949-9c39-d74bccd1e28b" />

<img width="763" height="452" alt="image" src="https://github.com/user-attachments/assets/aa13aa74-42a8-4180-af21-bb354a64811d" />

<img width="512" height="660" alt="image" src="https://github.com/user-attachments/assets/370e85d2-926b-4002-85b7-dbb888042d89" />

<img width="850" height="523" alt="image" src="https://github.com/user-attachments/assets/3022c50a-ccb7-4bf1-8106-afebffc4e470" />

<img width="763" height="452" alt="image" src="https://github.com/user-attachments/assets/53cd3c4f-b573-48e1-bf0e-1b7ca6c2c7d2" />

# Slack fixes

<img width="915" height="676" alt="image" src="https://github.com/user-attachments/assets/0088c273-ce7b-4673-9f3f-d4b6422518e9" />

