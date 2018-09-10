### GPO

Group Policy Objects are Active Directory containers used to store groupings of policy settings. These objects are then linked to specific sites, domains, or most commonly specific organizational units (OUs). According to Microsoft, “By default, computer Group Policy is updated in the background every 90 minutes, with a random offset of 0 to 30 minutes.“, which forces the application of specific settings to any machines in an OU/site where the GPO is linked. Sean Metcalf also just posted [a great article](https://adsecurity.org/?p=2716) explaining GPOs from an offensive perspective, which I highly recommend reading.

Group Policies can include security options, registry keys, software installation, and scripts for startup and shutdown and domain members refresh group policy settings every 90 minutes by default (5 minutes for Domain Controllers). This means that Group Policy enforces configured settings on the targeted computer.

The PowerShell Active Directory module can be easily installed on Windows Server 2008 R2 (and newer) by running the following command in an Administrator PowerShell console:

`Import-module servermanager ; add-windowsfeature rsat-ad-PowerShell`

### Use powershell to edit GPO

导入AD管理模块：

`import-module activedirectory`

相关链接：

https://technet.microsoft.com/library/hh967472(v=wps.620).aspx

**win2012 and windows 8**

-------------------------- EXAMPLE 1 --------------------------

This command creates a GPO in the domain of the user. The GPO is created with the specified comment.


`C:\PS>New-GPO -Name TestGPO -comment "This is a test GPO." `

-------------------------- EXAMPLE 2 --------------------------

This command creates a GPO in the domain of the user. The GPO is pre-populated with the settings of the Starter GPO.

`C:\PS>New-GPO -Name FromStarterGPO -StarterGPOName "Windows Vista EC Computer Starter GPO"`

-------------------------- EXAMPLE 3 --------------------------

This command creates a new GPO ("TestGPO"), links it to the "Marketing" OU in the contoso.com domain, and grants the "Marketing Admins" security group permissions to edit the GPO.

A GPO object is returned by the command, so you could continue to configure the new GPO by piping the output to other cmdlets. For example, you could set Registry preference items or registry-based policy settings by piping the output to Set-GPPrefRegistryValue or to Set-GPRegistryValue.

`C:\PS>new-gpo -name TestGPO | new-gplink -target "ou=marketing,dc=contoso,dc=com" | set-gppermissions -permissionlevel gpoedit -targetname "Marketing Admins" -targettype group `

### 获取OU信息

`Get-ADOrganizationalUnit -Filter 'Name -like "*"'`

### 添加GPO

`new-gpo -name testgpo | new-gplink -Target "OU=TEST,DC=len,DC=com"`

`Set-GPPrefRegistryValue -Name "testGPO" -Context computer -Action Create -Key "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MyClef" -ValueName Value1 -Value Value2 -Type string`

**注意，连接的OU中必须存在有-context中指定的物件，如user或computer。否则GP将无法生效。**

### 设置生效

客户端运行：

`gpupdate /force`

`gpresult -r`