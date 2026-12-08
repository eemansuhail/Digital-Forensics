# Compromised System Investigation

> Portfolio copy of my original academic report. Selected screenshots are retained; identifying details are covered with black boxes. Raw evidence, temporary transfer links, and some screenshots have been omitted. References to omitted screenshots may remain in the original narrative. The observed upload messages and scripts are indicators of possible exfiltration, not proof that a transfer completed.

# Digital Forensic Investigation Report

# 1. Introduction

This report presents the findings of a digital forensic investigation conducted within a compromised virtual machine. The objective of this investigation was to identify evidence of a security breach, determine the nature and purpose of the attack, analyze persistence mechanisms and assess the overall impact of the compromise with the tools learned within the course.

The investigation was performed in a controlled environment using methods learned in the course to preserve system integrity as well as extracting relevant artifacts.

# Setup: 

- Downloading the provided OVA file

<img src="Screenshots/image8.png" alt="Original lab screenshot 8" width="700">

- Extracting the ZIP folder and uploading onto the VMware

- Logged In

<img src="Screenshots/image7.png" alt="Original lab screenshot 7" width="700">

Windows 10 screen.

# B. Forensic Report

## Attack Objectives

- The attacker’s objective appears to be data exfiltration. This is supported by the PowerShell scripts:

<!-- -->

- test1.ps1

- test2.ps1

- test3.ps1

<!-- -->

- One of the scripts contains commands such as “write-output “uploading 3unsplash.jpg”. This indicates that files such as these were being transmitted out of the system and if they were left undetected, this type of attack could result in unauthorized data leakage and compromise of sensitive information within the system.

<img src="Screenshots/image2.png" alt="Original lab screenshot 2" width="700">

- Not only were the files transferred but there was also an attempt to remove evidence of their actions:

## Persistence Mechanisms

<img src="Screenshots/image6.png" alt="Original lab screenshot 6" width="700">

- The scheduled tasks using system commands did not reveal any tasks executing PowerShell scripts or suspicious programs. This suggests that the attacker may have relied on manual execution rather than automated system execution. However, the presence of multiple PowerShell scripts indicates that persistence could potentially be implemented through other means not immediately visible such as a user triggered execution or hidden start ups.

## Storage of Artifacts

- Evidence of the attack was hidden in the C:\Users\IR\Documents

- Command Prompt output showing something actively uploading

> <img src="Screenshots/image7.png" alt="Original lab screenshot 7" width="700">.

- The scripts were stored in a user accessible directory, which may indicate an attempt to blend in with the rest of the files within the system. The naming convention that was used such as “test1.ps1” suggests that there wasn’t a real attempt at hiding a file using a name but would still avoid immediate suspicion.

## Signs of Compromise 

- The first few indicators were listed such as:

\- Active command prompt displaying the file upload activity

\- Presence of multiple PowerShell scripts in the Documents folder

\- Unusual script behaviour related to file transfer

\- Unauthorized execution of scripts

\- Evidence of log in tampering

\- Attempt to remove traces of activity

## Investigation Process 

Mentioned at the end including multiple screenshots.

## Recommended for Mitigation

- To prevent similar attacks, several security measures should be implemented.

1\. PowerShell usage should be restricted through execution policies and monitoring. Unauthorized scripts should not be allowed to run.

Additionally user access controls should be strengthened by limiting administrative privileges and preventing users from executing unknown scripts.

# C. Investigation Process Images Used 

1.  Running “tasklist” command

<img src="Screenshots/image1.png" alt="Original lab screenshot 1" width="700">

2.  Filtering to find JPG files “dir /s \*.jpg”

Used this command because upon startup it showed a command prompt downloading two JPG files as shown in the setup section.

<img src="Screenshots/image4.png" alt="Original lab screenshot 4" width="700">

<img src="Screenshots/image2.png" alt="Original lab screenshot 2" width="700">
