# Ticket 1 (Update hostnames)

This code reads in the user provided name and sets it as the hostname and adds it to the list of hosts as 127.0.1.1.
<img width="578" height="394" alt="image" src="https://github.com/user-attachments/assets/50f07ed6-729e-4a6c-a232-090d17262b0c" />

This image shows the file being uploaded through scp to be run on each vm.
<img width="1054" height="198" alt="image" src="https://github.com/user-attachments/assets/ab811f77-360b-4060-acca-85274d1b4186" />

This image shows the script being successfully run on our management vm.
<img width="582" height="111" alt="image" src="https://github.com/user-attachments/assets/fe599ab9-9007-46bc-9ffa-e69d70b90744" />

This image shows me verifying the host resolution by pinging the hostname and receiving a reply.
<img width="475" height="222" alt="image" src="https://github.com/user-attachments/assets/6310e9fd-7970-40a8-8d2b-a4af8f0c7e05" />

# Ticket 2 (Configuration Setup Management)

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




