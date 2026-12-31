# picoCTF - Glory of the Garden

---

## Problem Statement

This file contains more than it seems.
Get the flag from garden.jpg.

---

## Hints

1. The challenge's hint is a single question, "What is a hex editor?". Take it literally rather than as a riddle. Nothing here needs a tool that decodes, extracts or transforms; it needs one that shows you the file as bytes. xxd and strings both do that, and either is enough on its own

2. The picture is not the hiding place. It renders correctly, its dimensions are right and its compressed image data is byte-for-byte what the photograph always was, so tools that dig into pixels have nothing to return. Spend the time on the file rather than on the image inside it.

3. A file can be longer than the data it holds. The format declares where its content ends, and a reader that honours that declaration stops there without objecting to anything that follows, which is why nothing you have opened so far has complained. So the interesting part of a 2.2 MB dump is not necessarily at the top of it.

---

## Solution

Open the terminal and navigate to the directory containing garden.jpg.

Run the following command:

`strings garden.jpg`

Check the output displayed in the terminal. The command extracts readable text from the image file, and the flag appears directly in the output.

---

## Screenshots

<img width="1278" height="349" alt="image" src="https://github.com/user-attachments/assets/f8a09bc5-d877-43ac-b040-d0e6d8a2650b" />

---

<img width="1252" height="455" alt="image" src="https://github.com/user-attachments/assets/73b6f62d-9fa9-40db-b842-740cb8c28bd8" />



