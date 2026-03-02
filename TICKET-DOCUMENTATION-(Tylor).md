Tylor's ticket documentation

## Ticket 2.1
<img width="309" height="63" alt="image" src="https://github.com/user-attachments/assets/c0c0fb1e-9405-404a-a837-747ba5abb790" />

<img width="548" height="72" alt="image" src="https://github.com/user-attachments/assets/bb7a6199-3fa3-4043-9924-b42748f4749c" />

<img width="512" height="236" alt="image" src="https://github.com/user-attachments/assets/74c28fba-c092-46b4-960b-a64de3407973" />

<img width="726" height="288" alt="image" src="https://github.com/user-attachments/assets/b3dba987-db24-47ad-bc46-8614f7bf56da" />
(a) Loaded — what does this line tell you?
(b) Active — what state is the service in and since when?
(c) Main PID — what is the process ID of hello.sh?
(d) The log lines at the bottom — what do they show?


<img width="737" height="230" alt="image" src="https://github.com/user-attachments/assets/4a78e736-23ab-4b7e-8d9b-f3f2ab1490ac" />

(a) What does the SyslogIdentifier= directive in your unit file do? Try changing it
to MyFirstService, reloading, and restarting. What changes in the journal output?
(b) Where is the output of echo in hello.sh being sent? Why does it appear in the
journal even though you did not configure any log file?

<img width="791" height="330" alt="image" src="https://github.com/user-attachments/assets/275c9f54-c381-40d6-bec9-686003132935" />
<img width="683" height="50" alt="image" src="https://github.com/user-attachments/assets/cb802133-6d45-413a-b418-7393468004c6" />

(a) What is the difference between systemctl start and systemctl enable? Can a
service be started but not enabled? Can it be enabled but not currently started? Give
an example of when each situation would occur in practice.
(b) After running systemctl enable hello.service, check what changed on the
filesystem:
What did systemd create, and why?

## Task B: Creating a Production-Style Service

<img width="502" height="397" alt="image" src="https://github.com/user-attachments/assets/1bcfaf97-5ba1-4fb3-9e78-90e8cf8be9b9" />

<img width="622" height="165" alt="image" src="https://github.com/user-attachments/assets/21f6b218-ea01-44f2-a4c9-08b2b6fd929d" />

<img width="621" height="130" alt="image" src="https://github.com/user-attachments/assets/893a2ade-6d0f-447a-ade2-a365f1b90d2a" />

<img width="510" height="123" alt="image" src="https://github.com/user-attachments/assets/8db6636e-361b-4ca7-a1e3-885b2d459672" />

<img width="512" height="564" alt="image" src="https://github.com/user-attachments/assets/f71c0904-8d20-4021-8f41-e7e0796af7db" />

<img width="910" height="462" alt="image" src="https://github.com/user-attachments/assets/059a8174-25a2-4822-b4ec-ca796a4cced0" />

Paste the output of systemctl status diskmon.service here. Identify the following
fields in the output: Loaded, Active, Main PID, CGroup, and the most recent log
lines.