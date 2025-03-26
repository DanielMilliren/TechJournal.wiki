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

# Ubuntu Server Set-up

This section details setting up Ubuntu Server:

## Configuring Networking

Generally speaking, Ubuntu Server does not use nmtui or some other GUI for this. Instead, do the following steps:

1. Run `sudo nano /etc/netplan/00-installer-config.yaml` and set the YAML to read something similar to below (citing [this article](https://vitux.com/how-to-configure-networking-with-netplan-on-ubuntu/) titled "How to Configure Networking on Ubuntu with Netplan" by Karim Buzdar):

![prep_step1](https://github.com/user-attachments/assets/a214244b-bea3-42b1-9555-ace2ae185ad1)

The format is as follows (noting that YAML uses double spaces for indentation, not tabs):

```yaml
network:
  ethernets:
    ens192:
      addresses: [10.0.5.12/24]
      gateway: 10.0.5.2
      dhcp4: no
      nameservers:
        addresses: [10.0.5.5]
  version: 2
```

Replace the IP addresses with the ones for your system. The addresses in brackets are lists. Multiple ip addresses, such as for a DNS, would be `[10.0.5.5,8.8.8.8]`, for example.

## Creating an Admin

The process of creating a named administrator only really differs from how it's done on CentOS 7 in one respect: As _Vitux_'s staff point out on [their article](https://vitux.com/how-to-make-a-user-an-administrator-in-ubuntu/), the admin group is named `sudo` on Ubuntu instead of `wheel` (`sudo` being short for "sudoers", users who can use sudo to execute commands as if they were a different user). So to turn a user into a sudoer/admin, all you have to do is input the following command:

```bash
sudo usermod -aG sudo your.name-adm
```

Where `your.name-adm` is the name of the user you want to make admin.

## Docker commands

Docker is a useful option for running programs in contained execution environments. Some particularly common commands are:

### docker run

As per [Docker's documentation](https://docs.docker.com/reference/cli/docker/container/run/), the command `docker container run` (which has the alias `docker run`) runs the command you put after it in a docker container, pulling an image if need be.

The relevant switches are:

* `-d` or `--detach` - This means that the container is launched as a daemon and doesn't occupy the terminal itself.
* `-p 127.0.0.1:80:4000` or `--publish 127.0.0.1:80:4000` - This maps the host port 4000 to the container's port 80. This process is known as "publishing" a port in the context of Docker.
* `-P` or `--publish-all` - This maps all of the container's ports to random host ports. This and `-p` are commonly used to defeat exploiters and force them to do a TCP scan, which makes the entire attack obvious.
* `--rm` - This deletes the container and its associated volumes once it exits. Great for one-off docker commands.
* `--restart` - This can have the values of `no` (never restarts), `on-failure:10` (restarts on failure, unless it has failed 10 times or more; you can replace 10 with any number), `always` (always restarts; if manually stopped, it will restart when Docker itself is restarted), and `unless-stopped` (always restarts unless it was manually stopped).
* `--device=<device_path>` - Replace `<device_path>` with the device in question. This gives a container direct access to a specific device, useful if, for example, you need a program to have access to a USB drive.

### docker compose up

As per [Docker's documentation](https://docs.docker.com/reference/cli/docker/compose/up/), the command `docker compose up` is used to build and start containers for services. There are some important switches I'd like to cover here as well, namely:

* `-d` or `--detach` - This is identical to how it works with `docker run` - the command starts daemons instead of having the programs be in the terminal.
* `-V` or `--renew-anon-volumes` - This means that docker-compose will recreate the containers' volumes instead of using leftover data from previous volumes.
* `-w` or `--watch` - This means that containers will be _rebuilt_ every time the source code of the container is updated. This might be useful for services that need their source code to be updated semi-frequently, as this avoids some of the hassle of manually rebuilding the container each time.
* `--force-recreate` - Forces the container to be recreated, even if nothing has changed.
* `-y` or `--y` - This assumes yes to all prompts that docker-compose would normally show.

# Git Commands and SSH Troubleshooting

SSH and Git are complicated programs. I'll focus on some key issues I faced during the lab:

## PuTTY from a Windows computer that has no browser

Windows 10 and later versions of Windows come with the Windows version of Curl pre-installed, which I learned from Kumar Surender's article for _4sysops_, which I link to [here](https://4sysops.com/archives/how-to-use-curl-on-windows/). In order to download a file hosted on a website on a Windows machine that does not have a browser, here are the steps you need to take:

First, open the normal command prompt. In PowerShell, `curl` is an alias for Invoke-WebRequest, and that takes priority over the actual Curl for Windows program in PowerShell.

Second, on a machine that does have a browser, right-click the download button or download link for the file you want to download from its official site and click the `Copy Link` option from the right-click menu. Paste this into some sort of text editor.

Third, on the machine that you are actually trying to install the software on, copy the URL by hand into the following command (where `<URL>` stands for said URL):

```
curl -OL <URL>
```

Once that is done, you should have the file in question in the directory you ran curl in.

## Git. Just Git stuff.

Generally speaking, git is a simple-to-use program. The main commands you need to know are:

* `git add <files>` - Replace <files> with a list of files to add to the changes made in the commit. For adding all changes to the commit, go to the root directory of the repository and type `git add .` to add everything in the repo.
* `git commit -m "string"` - The `"string"` can be literally any string you want. This makes it so that it doesn't send you into a text editor, thereby making minor commits less annoying to make.
* `git commit` - Not using `-m "string"` automatically sends you into a text editor. This is better for big commits.
* `git push` - Pushes the changes upstream.
* `git pull` - Pulls the upstream version of the repo you are in.
* `git clone <SSH-or-HTTPS-URL>` - The argument `<SSH-or-HTTPS-URL>` can be either a URL or it can be of the form `user@url:path/to/repo`. Github provides both of these for those using git on its website whenever you click on a repo.

## Troubleshooting Ubuntu's sshd

I had to troubleshoot sshd quite a bit. I've drawn from two articles for this section:

* _TheLinuxCode_'s article "Troubleshooting SSH Key Authentication – A Comprehensive 2800+ Word Guide" - https://thelinuxcode.com/troubleshooting-ssh-key-authentication-a-comprehensive-2800-word-guide/
* The page on Ubuntu's community wiki about OpenSSH's implementation of SSH keys - https://help.ubuntu.com/community/SSH/OpenSSH/Keys

I'll only discuss some of the possible issues here, but please know that there are more issues that can arise and that it is a good idea to check the original articles.

### Permissions

The permissions on whatever your authorized_keys file is needs to be `0600` (in octal notation) and the folder it is in must have `0700` permissions (also in octal notations). SSH does not like it very much when this is not the case because any looser and it can be modified or read by other users on the same machine. The user that the authorized_keys file belongs to must be the owner of the file, and group ownership must be given to the group corresponding to that user.

### Config Shenanigans

In `etc/ssh/sshd_config`, make sure to append `PubkeyAuthentication yes` and `RSAAuthentication yes`. If those lines aren't in there, SSH keys that use RSA won't work.

### Encrypted Drives

Some Linux distributions, most notably Ubuntu and Fedora, encrypt home directories until after you've logged in, rendering any authorized_keys file located in a home directory useless. Fix this by moving the authorized_keys file to a different path and adding `AuthorizedKeysFile <path>` to `/etc/ssh/sshd_config`, where `<path>` is the absolute path of the authorized keys file.

# Ansible Lab: A How-To for using Ansible to deploy systems:

Let's first start with how to create a deployer account:

## Deployer Accounts

Do this process on both the controller and all machines that you want to manage via Ansible:

First, create an account named `deployer` using `useradd`, then add that user to whatever the sudoer group on your OS is via `usermod` (that group is `sudo` on Ubuntu and `wheel` on CentOS 7). Next, create a text file under `/etc/sudoers.d/` that contains the following line:

```
deployer ALL=(ALL) NOPASSWD: ALL
```

The purpose of that line is to prevent DDOSing the controller machine.

Next, let's get the keys set up so that you can securely authenticate. As per [Github's docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent), type the following in succession:

```
sudo -u deployer ssh-keygen -t rsa -b 4096
sudo -u deployer ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub <hostname-01>
sudo -u deployer ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub <hostname-02>
sudo -u deployer ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub <hostname-03>
# ... and so on. The amount of times you have to do the ssh-copy-id line is the number of machines you want to manage via the controller.
# Also note that the CONTROLLER's key should be password-protected.
```

Now you have passwordless auth without sudo spamming password requests, which is perfect for Ansible.

## Setting up Ansible on Windows

The above is not possible on Windows. Instead, for a windows machine you want to manage via Ansible, set the Windows Update Service to automatic and run the following commands:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
```
I then went into regedit and manually added the item `DefaultShell` with a string value `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` into `HKEY_LOCAL_MACHINE:\SOFTWARE\OpenSSH\`. The Windows Registry is far more annoying to handle than the Linux equivalent (the `/etc` folder), but doing this once on every windows system to be managed by Ansible is necessary, and this particular instance of manual Registry manipulation isn't too annoying.

## Ansible Installation

Install ansible using the command `sudo apt install ansible sshpass python3-paramiko`. Now that that's done, the next step is the config. Ansible needs a config at `/etc/ansible/ansible.cfg` to run. Thankfully, [Harsh Mishra](https://dev.to/harshm03/ansible-installation-and-configuration-guide-for-beginners-32g6) has an excellent blog post with a sample config on _Dev.to_, the modified version of which I used is below:

```
[defaults]
inventory = ./inventory
remote_user = deployer
log_path = ./ansible.log
timeout = 30

[privilege_escalation]
become = true
become_method = sudo
become_user = root

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = true
control_path = %(directory)s/%%h-%%r
```

Make this config writeable to all users (`sudo chmod 777 /etc/ansible/ansible.cfg`). Now, Ansible should be able to run.

## Playbooks

The playbooks I used are put down below and can be copy-pasted:

Cockpit on CentOS 7 (`roles/cockpit.yml`):

```yaml
---
- name: Install Cockpit
  hosts: webmin
  roles:
    - linux-system-roles.cockpit
  vars:
    cockpit_packages: default
- name: Setup firewall
  hosts: webmin
  roles:
    - fedora.linux-system-roles.cockpit
  vars:
    firewall:
      service: cockpit
      status: enabled
```

This installs an old version of cockpit [that doesn't play nice with modern browsers](https://github.com/cockpit-project/cockpit/issues/17773).

The second playbook, `roles/httpd.yml`, is an attempt at installing httpd using ansible (keyword: attempt):

```yaml
---
- name: Install HTTPD
  hosts: ansible01
  roles:
  - bertvv.httpd
  tasks:
  - name: Open port 80/tcp
    firewalld:
      port: 80/tcp
      permanent: true
      state: enabled
  - name: Open port 443/tcp
    firewalld:
      port: 443/tcp
      permanent: true
      state: enabled
  - name: Open port 80/udp
    firewalld:
      port: 80/udp
      permanent: true
      state: enabled
  - name: Open port 443/udp
    firewalld:
      port: 443/udp
      permanent: true
      state: enabled
```
The end result didn't work, possibly due to a bug in bertvv's package. The role doesn't put anything in /var/www/html/, and even when I put html in there, the httpd doesn't work for some reason.

The last of the three playbooks I made for the lab is `roles/windows_software.yml`, shown below:

```yaml
---
- name: Install Firefox and 7zip
  hosts: windows
  tasks:
    - name: Install Firefox and 7zip
      win_chocolatey:
        name:
        - firefox
        - 7zip
        - notepadplusplus
```

This installs Firefox, 7zip, and Notepad++ via Chocolatey onto all the hosts with the windows tag. The inventory I used is as follows:

```
[ansible01]
ansible01-daniel

[webmin]
ansible02-daniel

[windows]
mgmt01-daniel
wks01-daniel
```

# GPOs and OUs: A PowerShell How-To:

I'll cover three things in Active Directory here: Creating and deleting OUs, moving items from one OU to another, and getting event logs via PowerShell.

## Creating and deleting OUs

The command [New-ADOrganizationalUnit](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit?view=windowsserver2025-ps) can be used to create an OU as follows:

```powershell
New-ADOrganizationalUnit -Name "Test OU" -Path "DC=example,DC=com"
```

The `-Path` parameter is what's known as a distinguished name. In Active Directory, there is a way of specifying objects in Active Directory by a string. The highest-level element is to the right, unlike filepaths. Between each element is a comma (with _no spaces_). The domain name is specified using sections of the form "DC=example", and any hypothetical OUs that the new OU is under would be after the DC elements (so to the left) as "OU=Example OU".

The process of _deleting_ an OU is harder: OUs have protection against accidental deletion by default. As per [Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adobject?view=windowsserver2025-ps) and Michael Reinders' article for _Petri_ titled ["How to Delete a Protected OU"](https://petri.com/delete-protected-ou-active-directory/) works on OUs as well, and the command to disable protection from accidental deletion is as follows:

```powershell
Set-ADObject -Identity “OU=Test OU,DC=example,DC=com” -ProtectedFromAccidentalDeletion:$false
```

Then you can remove the OU as follows, as per [Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/activedirectory/remove-adorganizationalunit?view=windowsserver2025-ps) and the aforementioned article by Reinders:

```
Remove-ADOrganizationalUnit -Identity “OU=Test OU,DC=example,DC=com” -Confirm:$false
```

## Moving items between OUs

As per [Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/activedirectory/move-adobject?view=windowsserver2025-ps), you can move an object from one OU to another using the following command:

```powershell
Move-ADObject -Identity "CN=Example Obj,OU=Test A,DC=example,DC=com" -TargetPath "OU=Test B,DC=example,DC=com"
```

## Finding events

You can find all instances of a specific kind of event from a given Event Log as follows, as per [Microsoft Learn's article on Get-EventLog](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-eventlog?view=powershell-5.1):

```powershell
Get-EventLog -LogName <log_name> -InstanceId <event_id>
```

`<log_name>` is the name of the log as shown in Event Viewer, and `<event_id>` is the numerical event ID given by Event Viewer for that kind of event.

# AD Certificate Services

AD Certificate Services allows for the creation of a certificate authority, or an internet service that issues cryptographic certificates to websites.

These services work through what is essentially blockchain technology: There's a single cryptographic root of trust called a "Root CA", and each CA below that is proven trustworthy by that root CA. These CAs below the root CA are called "Subordinate CAs", and are the CAs that issue certificates to websites.

The steps for setting this kind of system up for yourself, assuming two Windows Server machines **root-cert** and **subord-cert**, are as follows:

* Install AD CS on **root-cert**.
* Configure **root-cert** as follows:
* * Configure **root-cert** to have the CA role.
* * Configure **root-cert** to use the setup type **Enterprise CA**.
* * Configure **root-cert** to be a root CA.
* * Make a private key with SHA512 as its algorithm and with a 4096-bit key length.
* * Specify a common name and set the validity period to the length of time you wish the original certificate to remain trusted for.
* Install `Features > Remote Server Administration Tools > Role Administration Tools > Active Directory Certificate Services Tools > Certification Authority Management Tools` onto **sub-cert**.
* * Go into AD CS on **sub-cert**'s Server Manager side bar, right-click **root-cert**, and then click the Certificate Authority option in the right-click menu.
* * In the certsrv window that pops up, right-click the root CA. The root certificate will be in `Properties > General` as "Certificate #0".
* Install AD CS on **sub-cert**. All configurations remain the same, except:
* * The roles installed in configuration are CA and Web Enrollment. This installs a bunch of IIS roles - don't change the IIS configs from their defaults.
* * Select Subordinate CA instead of Root CA as the type of certificate authority.
* * A new option between manually getting the Root CA to sign the cert and performing an automatic cert request to the Root CA will exist. Choose the automatic cert request option.
* The new cert for the subordinate CA is accessible in a similar way to the root CA's, just right click on **sub-cert** instead of **root-cert** in Server Manager's AD CS menu instead.

Now that the subordinate CA is set up, let's have some fun with it, shall we:

* Let's make a new cert template:
* * From the certsrv window for **sub-cert**, right-click on `<sub-cert-common-name> > Certificate Templates`, and then select `Manage` from the right-click menu.
* * Right-click on a template in the new window and click `Duplicate Template`. This will open a template creation wizard with the properties copied from the template you right-clicked on. In this case, I duplicated `User Template` and did the following to the new template via the creation wizard:
* * * I added the `Smart Card Logon` extension (under `Extensions > Edit...` in the wizard).
* * * I removed the email from Subject Name and alternate subject name. (The Subject Name has its own tab.)
* * * I then gave Enroll and Autoenroll permissions to `Authenticated Users` (under the certificate template's `Security` tab).
* Let's now set up autoenroll for all users:
* * Go into `Tools > Group Policy Management` on whatever computer is used to manage AD. For this lab, the subordinate CA was mgmt01-daniel and the root CA was ad01-daniel, so therefore, I did this on **sub-cert**, which was mgmt01-daniel for this specific lab.
* * Go right-click on your domain in the new window and select "Create a GPO and Link it Here...".
* * * Name this GPO something indicative of its role as an autoenroll policy. This lab required me to use the name "Champ Lab Users", but in production, please use something like "Autoenroll All Authenticated Users".
* * * In the GPO policy window that opens, the autoenroll setting is under `User Configuration > Policies > Windows Settings > Security Settings > Public Key Policies` as `Certificate Services Client - Auto-Enrollment`.
* * * Double-click the aforementioned autoenroll setting, check all the checkboxes, and set Configuration Model to `Enabled`.

Now, any computer in the domain will give users who log on their own user certificate with a extension for ID cards. This is great in production as an incredibly hard-to-subvert authentication measure. The cert will show up in Microsoft Management Console's Certificate snap-in (which has to be enabled via a menu under `File > Add/Remove Snap-ins...`) on any computer on the network that has Microsoft Management Console.

## A side note about Windows Admin Center

Windows Admin Center is an alternative for Server Manager... but it's web based. It is currently impossible to log into WAC's current version using Firefox or Internet Explorer. This was required by Prof. Joe Eastman for the lab, so here is what you need to do to install and log into Windows Admin Center:

### Sources

* https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/support/known-issues
* https://learn.microsoft.com/en-us/answers/questions/2199856/how-do-i-log-into-the-windows-admin-center-(v2)-af)
* https://info.microsoft.com/ww-landing-windows-admin-center.html

### Steps

1. Go install Windows Admin Center on **sub-cert** from [Microsoft's download page](* https://info.microsoft.com/ww-landing-windows-admin-center.html).
2. Open Windows Admin Center in Google Chrome (_not_ Firefox).

And voilà! You are now in Windows Admin Center!