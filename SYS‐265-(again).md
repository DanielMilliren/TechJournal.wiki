This is my page for SYS-265 (again).

# Lab 0 (Routing and Windows) : _Id est_ prep work.

Configuring pfSense is done as follows:

* Step 1: Make sure that there are two network adapters, em0 and em1, such that em0 connects to the WAN and em1 connects to the LAN. This is tied to option 1 in pfSense's main menu.
* Step 2: Go to option 2 in pfSense's main menu.
* Step 3: Set em0's network address to whatever's assigned to you. Don't set this to use DHCP.
* Step 4: Set em0's subnet mask to /24 (this class's shared WAN and each student's LAN are all set to a subnet mask of 255.255.255.0, which is /24 in slash notation). In pfSense terms, just input `24`.
* Step 5: Set em0's upstream WAN to whatever it says in the Network Assignments doc.
* Step 6: Input nothing for IPv6.
* Step 7: Say no to HTTP for webConfigurator.
* Step 8: Set em1's network address to 10.0.5.2. Again, don't use DHCP.
* Step 9: Set em1's subnet mask to /24 (see Step 4 as to why and how to input this).
* Step 10: Input nothing for upstream gateway (this is a LAN!) and IPv6.
* Step 11: Say no to using HTTP for the webConfigurator. This is because HTTP is not secure.

***

Configure the workstation as follows (Before configuring any LAN device, make sure its network adapter is only connected to your LAN):
* Step 1: Log into the deployer account and run `lusrmgr.msc`.
* Step 2: Create a new user. Name it after yourself: `<name-goes-here>-loc`
* Step 3: Go generate a strong password and set your password to that, and uncheck the box that says "User must change password at next login" if you don't want to have to set it again.
* Step 4: Add the new user to the Group "Administrators".
* Step 5: Log out and switch to the named admin account you just made.
* Step 6: Configure your workstation's hostname to `wks01-<firstname-goes-here>`. This is under `This PC > Properties > Change settings > Computer Name > Change...` and is referred to as the "computer name".
* Step 7: Go to the IPv4 menu for your workstation. (This is in `Settings > Ethernet > Change adapter options > Ethernet0 (right-click menu) > Properties > Internet Protocol Version 4 (TCP/IPv4) > Properties)
* Step 8: Configure this as follows:

> Use the following IP address:
>
> IP Address : 10.0.5.100
>
> Subnet Mask : 255.255.255.0
>
> Default Gateway : 10.0.5.2
>
> Preferred DNS : 10.0.5.2
>
> Alternative DNS : (Nothing)

* Step 9: Once your Active Directory and your named administrator is set up (go down to see info for that), join this to the domain. This is in the same menu where you change the hostname.
* Step 10: Enter the named admin's credentials.
* Step 11: Once it restarts, change the DNS to 10.0.5.5 (or wherever your ADDS server is).

***

To configure your ADDS server:

* Run `sconfig` and do the following:
** Set its IP to 10.0.5.5.
** Set its subnet mask to 255.255.255.0.
** Set its gateway and preferred DNS to 10.0.5.2.
** Make sure it's set to manual updates.
** Set the computer name to ad01-<your-name-here>.
** Exit sconfig.
* Run `powershell`, then run the following commands and say yes to everything:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName <your-name-here>.local
```

* Once that's done, type `exit` to leave PowerShell, and then type `whoami`. You should now be domain admin.

***

Here's how to make a management server:

* Step 1: Repeat the steps 1-5 that you did for the workstation.
* Step 2: Set the hostname to `mgmt01-<your-name-here>` and join mgmt01 to your domain.
* Step 3: Set the IP address to 10.0.5.10, the subnet mask to 255.255.255.0, the gateway to 10.0.5.2, and the DNS to 10.0.5.5.
* Step 4: Install the following features via Server Manager (under `Manage > Add Roles and Features`):
** AD DS and AD LDS Tools
** DHCP Server Tools
** DNS Server Tools
** File Services Tools
** NOTE: All of these are under `Remote Server Administration Tools > Role Administration Tools`.
* Step 5: Make two users via AD Users and Computers (under Tools), and set their passwords:
** <firstname>.<lastname>
** <firstname>.<lastname>-adm
* Step 6: Add the domain user that ends in "-adm" to the Group "Domain Admins".
* Step 7: Log out of the unnamed Administrator and into your named admin account.

Now get your DNS working:

* Step 1: Go into `Tools > DNS > ad01-<yourname> > Reverse Lookup Zones`
* Step 2: Click the folder icon and go through the wizard. Select the IP address option and type the network address in when presented.
* Step 3: Go to `DNS > ad01-<yourname> > Forward Lookup Zones > <yourname>.local` and create A records for fw01 and all of your domain computers.
* Step 4: Go back to `Tools > DNS > ad01-<yourname> > Reverse Lookup Zones > 5.0.10.in-addr.arpa` and create PTR records for all of the domain computers.


***

Related pages:

* [DNS Record Types](https://github.com/DanielMilliren/TechJournal/wiki/DNS-Record-Types)

Topics I'd like to learn about:

* DNS Record Types
* Active Directory
* pfSense and firewalls

# Lab 1: On Remote PowerShell

Because my SYS-255 tech journal didn't describe remote powershell that well, I've decided to pool resources from [Chris Hoffman's article for HowToGeek about Remote PowerShell](https://www.howtogeek.com/117192/how-to-run-powershell-commands-on-remote-computers/) here for reference.

First, let's see how to run a remote command:

```powershell
Invoke-Command -ComputerName <ip-or-url> -ScriptBlock { <insert-commands-here> } -Credential <insert-username-here>
```

The URL must correspond to a computer that allows remote PowerShell connections from the network you're coming from. The following command can be used to enable remote PowerShell _by default_:

```powershell
Enable-PSRemoting -Force
```

(PROTIP: Don't run this command on something that faces the open internet without a firewall that automatically blocks SSH and remote PowerShell attempts)

For more complicated tasks, a proper remote session can be started as follows:

Enter-PSSession -ComputerName <ip-or-url> -Credential <insert-username-here>

This starts a remote PowerShell session as if you were logged into PowerShell on the target machine. Follow the rule of least privilege. The following four possibilities for accessing a Windows system are in order of least privilege to most privilege:

Invoke-Command > Enter-PSSession or Remote Desktop > Physical access

## On SNMP 2.0:

SNMP 1.0 and 2.0 are incredibly vulnerable due to sending their passwords in plaintext, but the sheer ubiquity of attacks that involve poorly configured or insecure SNMP is severe. According to [Tony Howlett's article on SNMP attacks for _ITProToday_](https://www.itprotoday.com/vulnerabilities-threats/the-hidden-threat-of-snmp), SNMP is one of the top 10 most common targets for cyberattacks, with Howlett's article outright saying the following:

> Such longstanding SNMP concerns are sufficient reason to review your network and disable SNMP where possible. (Howlett)

Yikes. The two types of commands in SNMP, according to the article, are GET commands (queries) and SET commands (remotely setting parameters). In an unencrypted protocol, this can be used by bad actors to maliciously alter router or server parameters to cause harm.

## Topics I'd like to learn more about:

* Remote Powershell
* SSH (Secure Shell)
* tcpdump
* SNMP 3.0 (and how to implement it)