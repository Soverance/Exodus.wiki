## Configure ExodusConfig.xml
Before you can build this project yourself, you must first make a copy of the "ExodusConfigSample.xml" file located in the root directory, and rename it to "ExodusConfig.xml"  In the new ExodusConfig.xml file, modify the entries to reflect the configuration for your specific environment.  

When building this project in Visual Studio, know that the "ExodusConfig.xml" file must be present within the build directory before this service will run.  You must ensure that this file is copied during every build process.  In the Solution Explorer, right-click the "ExodusConfig.xml" file and select "Properties", then set the value of the "Copy to Output Directory" attribute to "Copy Always".

## Exodus Config

### Files
> This feature simply mirrors a file share, from one disk to another.  Here at Soverance, we use this feature to create a mirror of our asset repository, which includes all of the raw assets we use to make our games.
* **Enable Mirror** - _Whether or not to enable the RoboCopy File Mirror feature; file share mirror is disabled when set to false_
* **Source** - _The UNC path of the original source file share you wish to replicate_
* **Destination** - _The UNC path of the destination file share you wish to replicate to_
> _Exodus does not currently support mirroring more than one file share_

### Hyper-V
> This feature creates a full backup of every virtual machine in a Hyper-V cluster.  Our Hyper-V cluster at Soverance contains all the VMs that support our company, such as domain controllers, database servers, and various internal applications.  
* **Export All** - _Whether or not to enable the Hyper-V cluster export feature; Hyper-V export feature is disabled when set to false_
* **Host To Query** - _The Hyper-V host for which you wish to export all virtual machines_
* **Backup Destination** - _The UNC path of the destination file share where you wish to store virtual machine images_
* **Backups to Retain** - _The maximum number of virtual machine images you wish to retain in the Backup Destination; if more backups exist than the number specified here, they are deleted._
* **Admin User** - _A user with administrative rights_
* **Admin Pass** - _The administrator's password_
* **Domain** - _The name of the Active Directory domain for which the Hyper-V host is a member_
> _Exodus does not currently support exporting more than one Hyper-V cluster._

### IIS
> This feature enables a web interface with which to control and monitor the Exodus service.  _This feature is currently incomplete_.
* **Site Name** - _The name of the Exodus website served by IIS_
* **Site Address** - _The URL you wish to bind to this website; note that you will need to manually configure the DNS records for this address wherever your domain's DNS zone is resolved. Soverance recommends hosting this application within your intranet (i.e., with an address that is resolved locally on your LAN). For example, if your Active Directory domain is contoso.com, you might host this app at exodus.contoso.com, and simply create a new CNAME record for that name that points to your Exodus server._
* **Local Path** - _The local file path of the Exodus installation on the server_
