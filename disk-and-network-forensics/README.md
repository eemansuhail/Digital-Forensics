# Disk and Network Forensics

> Portfolio copy of my original academic report. Selected screenshots are retained; identifying details are covered with black boxes. Raw evidence, temporary transfer links, and some screenshots have been omitted. References to omitted screenshots may remain in the original narrative.

# Lab 4

## 2. Adding New Hard Disk 

## 3. Scanning New Disk

<img src="Screenshots/image8.png" alt="Original lab screenshot 8" width="700">

<img src="Screenshots/image26.png" alt="Original lab screenshot 26" width="700">

## 4. Storing Files on Partition

### Creating New Partition

<img src="Screenshots/image22.png" alt="Original lab screenshot 22" width="700">

<img src="Screenshots/image23.png" alt="Original lab screenshot 23" width="700">

## 4. Image of Partition & Storing 

- Using dd

### Creating New Filesystem Within 

<img src="Screenshots/image5.png" alt="Original lab screenshot 5" width="700">

### Adding Files

## 6. Importing Files

Using the [<u>a temporary file-transfer service</u>]([link omitted] temporary file-transfer service) on Ubuntu, I gzipped the file in Linux and uploaded it onto a temporary file-transfer service. I then started up Windows 10 and uploaded the filebin URL onto there and downloaded the compressed image.

### Mounting as Evidence

<img src="Screenshots/image21.png" alt="Original lab screenshot 21" width="700">

## 7. Recovering Files

These are the actual folders I made within the Linux environment:

## 7. Proof 

<img src="Screenshots/image12.png" alt="Original lab screenshot 12" width="700">

One of the files contains my Sheridan Student ID.

- Proof \#2

Using a md5sum command, I got the acquisition hash.

<img src="Screenshots/image6.png" alt="Original lab screenshot 6" width="700">

By right clicking the evidence tree, I was able to verify the hash:

<img src="Screenshots/image9.png" alt="Original lab screenshot 9" width="700">

# Lab 5

## 1. Transferring files into VM Windows 10

Using filebin URL within my computer’s browser:

Downloading on the VMware browser:

### Exfiltration file within Network Miner:

- **From the “Conversations” tab, bytes sorted under the Ipv4 tab:**

Source IP Address: 192.168.17.1

Destination IP Address: 192.168.17.133

Under TCP tab:

The first line says “Port 20” meaning the file was transferred using FTP.

The exfiltrated file:

### Malware file within Wireshark:

- Filtered using “DNS” keyword

<img src="Screenshots/image16.png" alt="Original lab screenshot 16" width="700">

\- The Domains of the traffic are suspicious because some of them contain random strings of letters which is commonly a generative algorithm malware. This is also called a “DGA” ([<u>[link omitted]>]([link omitted]).) as they generate domains using predefined words.

An example from this provided screenshot is “[<u>film24hd.us</u>]([link omitted])”.

Source IP Address: 192.168.122.219

Destination IP Address: 193.105.240.62

Associated Domain: film24hd.us

Resolved IP: 193.105.240.62
