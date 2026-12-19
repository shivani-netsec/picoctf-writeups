# picoCTF - Event Viewing

---

## Problem Statement

One of the employees at your company has their computer infected by malware! Turns out every time they try to switch on the computer, it shuts down right after they log in. The story given by the employee is as follows:

They installed software using an installer they downloaded online
They ran the installed software but it seemed to do nothing
Now every time they bootup and login to their computer, a black command prompt screen quickly opens and closes and their computer shuts down instantly.

See if you can find evidence for the each of these events and retrieve the flag (split into 3 pieces) from the correct logs!

---

## Hints

1. The challenge tells you to filter the logs by Event ID, and that instruction is also ruling out the shortcut. This log format stores its string values two bytes per character, so strings and grep over the raw file return almost nothing even when the text you want is sitting in it. Get the log into a parser before you search anything.

2. An Event ID means nothing on its own. It identifies a record only in combination with the component that wrote it, and the same number is reused across components. The three steps in the story were logged by three different parts of Windows, so each ID is a reference lookup against that part's documented events rather than something you can reason your way to.

3. The challenge asks what the software could have done, when it was run, that makes the machine shut down at every later login. Software that ran once and then keeps acting after every login has written an instruction into somewhere the system consults at login. Name that place and you have named the component whose audit records hold the story's middle event.

4. Each of the three records carries its piece in an ordinary readable string field, not in a hidden attribute or a binary blob. Look at the fields meant to hold a name or a comment and find the one holding something that is not a name or a comment. The pieces are not interchangeable, so assemble them in the order the story lists the events, which is also the order the records appear in the file.

## Solution

First, download the provided `.evtx` file and open it using **Windows Event Viewer**.

To investigate the challenge, we need to find three specific events based on the information given in the problem.


## 1.
The employee mentioned installing software downloaded from the internet. So, our first step is to check the software installation records.
**Event ID 1033** records Windows Installer activity and provides information about installed software.

After filtering, look for an entry related to a suspicious program named:

```text
Totally_Legit_Software
```

Open the event and check its details. We find the following string:

```text
YWNhZGVteXtFdjNudF92aTN3djNyXw==
```
Copy the string and decode it using CyberChef.This gives us the first part of the flag.


## 2.
The next clue says that the employee ran the software, but nothing appeared to happen.
**Event ID 4657** records modifications to registry values.Inside the event details, we find another Base64-encoded string:

```text
MXNfYV9wcjN0dHlfdXMzZnVsXw==
```
Decode it using the CyberChef.This reveals the second part of the flag.


## 3.
The final clue mentions that the computer shuts down immediately after login, and a command prompt briefly appears.

**Event ID 1074** records when a process or user initiates a system shutdown or restart.

While examining the event, look for the comment or relevant event details containing the following string:

```text
dDAwbF84MWJhM2ZlOX0=
```

This is the final Base64-encoded part of the flag. Decode it , this gives us the last part of the flag. Combine all three parts to get complete flag .

---

##  Screenshots

<img width="1153" height="218" alt="Screenshot 2026-12-19 150300" src="https://github.com/user-attachments/assets/6c64dd79-ff78-42cf-b10d-216e20158a37" />

---

<img width="1506" height="787" alt="Screenshot 2026-12-19 142607" src="https://github.com/user-attachments/assets/2cd4c64b-4d5e-4754-beff-50d9ea2c9c87" />

---

<img width="1128" height="173" alt="Screenshot 2026-12-19 150315" src="https://github.com/user-attachments/assets/4e4df70e-6ece-491b-8018-26ab255e5a6f" />

---

<img width="1488" height="683" alt="Screenshot 2026-12-19 142815" src="https://github.com/user-attachments/assets/b41ecd59-7f53-470e-9b73-9dd513236720" />

---

<img width="1032" height="127" alt="Screenshot 2026-12-19 150330" src="https://github.com/user-attachments/assets/f264e899-5963-4639-8623-ef16eae54067" />

---

<img width="1508" height="833" alt="Screenshot 2026-12-19 142919" src="https://github.com/user-attachments/assets/0975dbc7-e1e9-4970-90b6-bc40f1720611" />

---




