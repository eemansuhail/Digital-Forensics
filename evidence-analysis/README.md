# Digital Evidence Analysis

> Portfolio copy of my original academic report. Selected screenshots are retained; identifying details are covered with black boxes. Raw evidence, temporary transfer links, and some screenshots have been omitted. References to omitted screenshots may remain in the original narrative.

# Lab 1

Downloaded VMware using the provided instructions:

<img src="Screenshots/image16.png" alt="Original lab screenshot 16" width="700">

# Lab 2

## Enron Scandal - Research & Understanding

Enron was a large U.S. based energy company that collapsed in 2001 due to a massive accounting fraud scandal. Executives hid company debt using fake partnerships and misleading financial statements. When Enron was exposed, Enron filed for bankruptcy and thousands of their employees lost their jobs and investors lost billions of dollars. Several executives were later charged or convicted.

## Downloading the Dataset

<img src="Screenshots/image36.png" alt="Original lab screenshot 36" width="700">

Downloading the dataset from the provided link

## Importing Dataset into VMware

File uploaded into VMware Windows 10 desktop

Installing 7-zip in order to access the contents of the zip file. Due to the large amounts of all, extracting 500,000 individual items was too slow.

Extracting the file contents using 7-zip which will create a separate folder.

Uploading the file into Access Data FTK Imager:

## 4. Screenshots of Messages sent to CEOS.

Finding the messages that were sent to the CEOs Kenneth Lay and Jeffery Skilling, both who were convicted of felony charges. This section is separated into two sections, one for supportive messages and ones that express resentment.

Kenneth Lay’s Folder:

Jeffery Skilling’s Folder:

Both folders were found using manual search because they were sorted alphabetically based on last names.

### Support

- lay-k inbox (1730)

- Lay-k inbox (1698)

- Lay-k inbox (1756)

Actual Message:

“I don't know much about the vast world of business and i'm not extremely knowledgeable about the happenings within the corporation, but I do know about perseverance. I understand that you made Enron the powerhouse that it is through perseverance, and no matter how difficult things are right now, Enron will return to the top. I respect you a great deal as a businessman, and I know that you will find a way to bring the company out of these times.

Good Luck”

- skilling-j inbox (878)

### Criticism

- lay-k inbox (1810)

- lay-k inbox 1826

- lay-k inbox (1829)

- skilling-j inbox (1105)

## 5. Lobbyist Messages

### shapiro-r canada

### shackleton-s canada

### Analysis:

These screenshots show how Enron was actively trying to shape electricity deregulation in Canada, especially in Ontario and Alberta during the early 2000s.

In Ontario, Enron lobbyists discussed Premier Mike Harris’s plan to open the wholesale electricity market. They were concerned about the public backlash over the rising electricity and focused their attention on how deregulation could be presented as consumer friendly. The emails suggest using short term pricing and government contracts to make expanding their electricity market stable even if long term change could be expected. This shows that Enron was taking part in the political cover for deregulation.

The Alberta message (screenshot 4 from Hemscock - director of government affairs to Shapiro) is even more revealing. After the provincial election that strengthened the Conservation government, Hemscock celebrated this political shift in his message to Shapiro, stating they’re “well positioned to influence the Alberta government going forward”. They saw the election as a green light for deeper restructuring within the electrical sector of Canada. Hemscock also outlined plans to attract new generations and retailers. This demonstrates the clear intent to shape policies to suit Enron’s business related needs.

Hemscock to Shackleton:

Another email focuses on legal and regulatory loopholes. Enron wanted to apply ISDA derivation agreements to Canadian utilities, including Ontario Power Generation, which had part government ownership. Thus, revealing Enron was trying to introduce financial derivatives into public-sector electricity systems while avoiding regulation restrictions.

In conclusion, these messages show Enron was exporting a similar deregulation and trading strategy they used in California into Canada. By influencing the regulations and legal structures. Enron was positioning itself to benefit from the market change. This fits directly into the broader issue of the Enron scandal.

## 6. Dataset Important for Performing Forensics & eDiscovery

The Enron email dataset is important for digital forensics and eDiscovery because it contains real world corporate communications from a major company involved in an enormous financial scandal. Unlike textbook datasets, the Enron dataset includes authentic emails, attachments, and internal discussions that reflect how people actually communicate in the real online world within an organization. Due to it being so large with over 500 000 items, the dataset had been used extensively in academic research about information systems, computer science and software engineering around the world.

From a forensic perspective, the dataset allows investigators to practice evidence handling, searching, filtering, and analysis techniques using tools such as FTK images. Within this lab the dataset was used to locate emails related to Canadian government lobbying and electricity deregulation. This demonstrates how these datasets can help uncover hidden corporate strategies, political influence efforts and regulations that are not easily accessible in public records.

For eDiscovery, the dataset shows how internal emails can become legal evidence in lawsuits, and criminal cases. The Enron emails were used in real court cases to prove fraud and unethical behaviour. Tools such as keyword searching, filtering by sender, recipient or folder are tactics used in real investigations.

In conclusion, the Enron dataset plays a critical role in teaching digital forensics and eDiscovery because it provides a realistic environment for analyzing large volumes of data. Identifying evidence and understanding how internal communications can reveal misconduct, regulatory manipulation and hidden business strategies.

# Lab 3

## Initial Setup

1.  Downloaded the file from the provided link.

2.  Drag & drop it into the VMware.

3.  Extracted it using a 7 zip tool.

4.  Uploaded onto AccessData FTK Imager as an Image file -\> lab3.s01

## Search

### Setup Steps 

- Added the lab3.s03 file as an image using “add evidence” which worked and opened up 3 new folders under it.

<img src="Screenshots/image19.png" alt="Original lab screenshot 19" width="700">

### Unsuccessful Steps: 

- I attempted to add the file under the evidence tree, however it did not really work as the document/image contents were not visible and only showed hash values in the output box.

- Tried to mount the file as an image but it showed an error instead.

- I tried to mount the image disk to open a file but it did not work.

### Evidence

- File by the name of “secret evidence”, however the contents of the file are gibberish.

<img src="Screenshots/image11.png" alt="Original lab screenshot 11" width="700">

- After double clicking the image it showed a password prompt, in which I used a recovered password I found on a different file.

- After typing in the password, this is the outcome.

- The previous method being unsuccessful, I tried exporting the actual zip folder the image was contained in inside this pc -\> local disk -\> users -\> my account ([redacted]) -\> downloads. Then typed in the password “[redacted]” which open the evidence image.

<img src="Screenshots/image39.png" alt="Original lab screenshot 39" width="700">

- Some clues derived from the evidence such as the date and time of the image taken can be used to trace back to a crime based on timing.

### Secrets

- The recyclebin folder contained a file with the words “ ‘catch me if you can’ ”.

- elua.txt contains the words ‘[redacted]’ , possibly some sort of password.

<img src="Screenshots/image46.png" alt="Original lab screenshot 46" width="700">

- Under img/logfile.log contains an encrypted file detected using a tool within the AccessData FTK software.

<img src="Screenshots/image1.png" alt="Original lab screenshot 1" width="700">

- Another folder containing the words “Simple benign looking file” with the 2 files with the words within the two images shown above.

<img src="Screenshots/image27.png" alt="Original lab screenshot 27" width="700">

- The img folder within \[root\] contains 2 encrypted files that are supported by the NTFS file system.

<img src="Screenshots/image32.png" alt="Original lab screenshot 32" width="700">

- Found nothing within any of the files except for logfile.log.FileSlack.

- Contains a large amount of hex values. Exported it for further searching.

- When attempting to export the file, it caused an error window to pop up. The evidence was hidden using NTFS file slack, a technique that utilizes the unused space between the end of a file and the end of the last cluster assigned to that file. Because Windows does not zero out this slack space every time, it can be used to hide small amounts of data or fragments of files, making them invisible to standard file system viewers.

## Methods 

There were few methods that were used to hide the evidence. Firstly the image itself was contained inside a folder, and trying to export or copy it directly was not working. Due to the format of the zip file, trying to export it directly into your desktop resulted in no folder being exported at all.

The way it worked was to export into your local disk user files, which made the file visible within downloads. The image itself was hidden behind password encryption, and the file containing the password was in a different folder altogether.

To throw an investigator off track regarding the evidence, 2 of the files within a folder were encrypted, with the content itself being illegible.

Antivirus softwares can also not detect such files due to the files being locked behind a password, so if a malware needed to avoid detection, it could potentially hide behind locked files in order to stay hidden until opened by the user.

## Sysinternals - Microsoft Autorun

- Downloaded autorun off of the web and ran the “Autoruns” file as administrator.

- The starting window opened after running as administrator.

- logons

- Services

- Scheduled Tasks

The Sysinternal tool chosen lists the startup tasks and processes was Autoruns. This tool displays all programs, services, scheduled tasks, and registry entries that are configured to run automatically when Windows starts.

After running Autoruns on the Windows VM, I observed several legitimate startup entries related to system services. For example, Microsoft OneDrive, VMware Tools. Microsoft Edge Installer, etc. These entries are digitally signed and verified by Microsoft or Broadcom VMware, which indicates they’re a trusted system component.

Furthermore, Autoruns provide a comprehensive view of startup persistence in Windows. It is an important forensic tool because it allows investigators to observe unauthorized or suspicious startup entries that could indicate malware in the system.
