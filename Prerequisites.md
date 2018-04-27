# Prerequisites
Before installing the Exodus Data Management Service, you must have a few things already in place:
* A Windows environment managed by Active Directory
* A Microsoft Windows 2016 server on which to install the Exodus service

**_Do note that this application has not been tested on any other operating systems. It is not supported on Server 2012, Server 2008, or any previous versions of Windows (even if it would probably run just fine...)_**

The Windows Server you install the Exodus Service on must have the following roles and features installed or enabled:

* Microsoft File Server
* Microsoft IIS Web Server
* Microsoft .NET 4.6 or better
* Microsoft Hyper-V Module for Windows PowerShell
* Microsoft Active Directory Module for Windows PowerShell

## Create and apply a WinRM Group Policy to the Domain
Exodus Data Service requires that WinRM be enabled on all machines that will interact with the Exodus service.  The preferred method is to do this via Group Policy within an Active Directory domain.  Enabling WinRM requires three major configurations: setting the WinRM service to auto-start, allowing the WinRM service through the firewall, and finally whitelisting IP addresses allowed to connect to the WinRM service.  All three of these configurations can be placed into the same GPO, and it is recommended to do just that.

### Configure WinRM service to auto-start
* **Computer Configuration -> Preferences -> Control Panel Settings -> Services**

Add a new service to the GPO, targeting the Windows Remote Management (WinRM) service with the Action type "Start service".  You can leave the other settings at default (which should be "No Change").

### Configure WinRM inbound firewall rule
* **Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Windows Defender Firewall with Advanced Security -> Inbound Rules**

Add a new inbound rule targeting the Windows Remote Management service, which runs over TCP port 5985.  You should select the predefined ruleset available for this service.  Allow the WinRM service on the Domain firewall profile (_do not allow this service on Public or Private profiles_).  Leave all other settings at default.

### Whitelist WinRM connection addresses
* **Computer Configuration -> Administrative Templates -> Windows Components -> Windows Remote Management (WinRM) -> WinRM Service -> Allow remote server management through WinRM**

Set the policy to Enabled, and apply either an IPv4 or IPv6 filter as necessary.  To enhance security, Soverance recommends using a limited IP ranged within your network.

## Create and apply an Exodus AD Security Group to the Domain
For many features to of the Exodus Data Service to function, the computer accounts interacting with Exodus require Full Control permission to access the designated network shares that Exodus will write data to. To ensure all machines which interact with the Exodus service will have the appropriate permission level, you will need to create and apply a new security group to manage these permissions.

### Create a new Active Directory Security Group
You can create this group in any OU you wish to best organize for your domain. Add to the group every computer account which will interact with the Exodus service - this includes the Exodus server itself, the Hyper-V host you plan to export, all virtual machines you plan to export, and any destination file servers that will be written to. 

### Grant permissions to the security group
Any network shares that will be written to by the Exodus service must have their permissions modified to grant Full Control access to the newly created security group.  Ensure that this permission change is applied to both the File Share, as well as the NTFS folder-level security permissions.

### Update the Group Policy on each computer in the group
Active Directory will generally take care of this automatically over time, but you can force the issue in a new PowerShell window using the "**gpupdate /force**" commands and/or a machine reboot.  View the status of a machine's currently applied group policies using the "**gpupdate /r /scope computer**" command.
