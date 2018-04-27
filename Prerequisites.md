## Prerequisites
* A Hyper-V host as a member of an Active Directory domain
* A Microsoft Windows 2016 server on which to install the Exodus service (it cannot be installed on the Hyper-V host)

**_Do note that this application has not been tested on any other operating systems, and is not guaranteed to work on Server 2012, Server 2008, or any previous versions of Windows._**

The Windows Server you install the Exodus Service on must have the following roles and features installed or enabled:

* Microsoft File Server
* Microsoft IIS Web Server
* Microsoft .NET 4.6 or better
* Microsoft Hyper-V Module for Windows PowerShell
* Microsoft Active Directory Module for Windows PowerShell

## Configure Network Environment
* Enable WinRM on all machines that will interact with the Exodus service.  The preferred method is to do this via Group Policy within an Active Directory domain.
* If backing up to a network share, be sure to grant Full Control permissions over the share to the computer accounts which will interact with the share.
