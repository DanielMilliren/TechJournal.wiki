When administering systems, it is common to hear about "remote management" or "logging on remotely". For someone who has not performed administrative duties or network management before, this sounds absurd. In reality, remote terminals are a common occurence in both Windows and Linux administration, and do far more good than harm if configured correctly. Let's first look at the reasons why, and then I'll go over how to log on to a system remotely.

# Remote Terminals: Why?

The idea of logging on remotely to a computer sounds somewhat strange at first glance. However, there are significant advantages to SSH and Remote Powershell that are crucial:

**1. No Physical Access**

This is the big reason why remote administration is so commonplace. Physical access is a crucial vulnerability, with one of the classic reasons why, USB malware, still going strong, [https://www.bleepingcomputer.com/news/security/usb-drive-malware-attacks-spiking-again-in-first-half-of-2023/](according to BleepingComputer). And USB malware can be hard to analyze and look rather innocuous: [https://www.bleepingcomputer.com/news/security/hackers-push-usb-malware-payloads-via-news-media-hosting-sites/](This article, also on BleepingComputer,) describes a recent USB malware, EMPTYSPACE, that uses a malicious .lnk file and powershell script (which can look innocuous to the average employee) to download malicious data from seemingly innocuous sites such as Vimeo and Ars Technica.

Given the history of USB malware and other similar shenanigans as an extremely effective and cheap method of cracking, cybersecurity professionals must set a variety of defenses against physical access. Ideally, servers should only be physically accessed when absolutely necessary, such as for backups.

**2. Efficiency and Convenience**

In a large corporation, physically going between machines (possibly in different rooms) to try to troubleshoot them is inconvenient and inefficient, not to mention insecure. Remote PowerShell and SSH both stop that entirely, instead allowing you to sign in remotely without ever having to touch that machine. It takes far more time to physically walk from your Active Directory servers to the DHCP servers, or to the mail servers, or to the file servers, or whatever other servers you have than it does to simply open up PowerShell or PuTTY and log in remotely.

# How to use Enter-PSSession:

