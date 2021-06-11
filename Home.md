# Welcome to the MSTeamsScripts wiki!

Before you begin to use the scripts I would advise confirming your set-up before you begin (as below)  
  
  
## Check PowerShell version
1. Open Powershell ISE(as Administrator) and check version of windows PowerShell using the command below;

```
$PSVersionTable.PSVersion
```
[[/images/versioncheck.png|alt=Version result]]

2. If you do not have version 5.1 update as per [this](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-5.1) tutorial. At the time of writing, PowerShell 7.1 is not yet supported.
  
  
## Install MicrosoftTeams module
Once running PowerShell version 5.1, you can begin the installation of the Teams PowerShell Module. To install this module:
1. Open Microsoft Powershell ISE as Administrator.
2. Run the following command to install it from [PowershellGallery](https://www.powershellgallery.com/packages/MicrosoftTeams/2.3.2-preview)
```
Install-Module -Name MicrosoftTeams
```
Note: You may get a warning as below, it is primarily as PowershellGallery also has user submitted modules that can pose a security risk. The [MicrosoftTeams](https://www.powershellgallery.com/packages/MicrosoftTeams/2.3.2-preview) module however is maintained by Microsoft.
[[/images/installmodule.png|alt=Warning]]  
3. You have now installed the latest version of the Microsoft Teams PowerShell Module
4. To confirm which version you have installed you can use;
```
Get-InstalledModule
```
[[/images/installedMod.png|alt=Module Installed script]]

  
## Get your teams GroupId
You will need your Teams GroupId for most tasks.
1. First you will need to log into MSTeams via Powershell ISE. To do so I recommended being logged in to the Team via your app/browser.  Then using the following command line code that will allow you to connect to your account.
```
Connect-MicrosoftTeams 
```
A pop up should be open and your team details will be printed to the screen.
[[/images/connect.png|alt=connect to teams]]  

2. Now you need the Group ID of the Team that you would like to add the channels to.   
Use the command:
```
Get-Team -DisplayName <YourTeamNameHere>
```
[[/images/groupid.png|alt=display group id]]  
