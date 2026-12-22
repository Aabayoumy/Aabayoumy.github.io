---
title: "Time Sync Configuration in Active Directory"
date: 2023-01-13
draft: false
description: "Time Configuration in Active Directory"
slug: "ntp"
tags: ["Active Directory", "NTP", "Windows Time Service"]
showDate: true
showAuthor: true
showReadingTime: true
showEdit: false
showTableOfContents: true
showComments: true
---

{{< badge >}}
Active Directory
{{< /badge >}} {{< badge >}}
Windows Time Service
{{< /badge >}}

This is enhanced ver of old [Microsoft Article](https://learn.microsoft.com/en-us/archive/blogs/nepapfe/its-simple-time-configuration-in-active-directory)

## Why time sync in active directory is important?

- If client computer time out of sync from DC more than 5 min , Kerberos will not work, and DC will refuse to issue TGT :)
- Also DC's resolve replication conflict by comparing time.
- Business applications record operations time stamp ,and not synced time create issues, specially on Banks & governmental environment.

> You have 3 Options to set windows Time service setting
>
> 1.  Registry : Not recommended to directly edit Registry.
> 2.  Commands : you will execute w32tm command on each computer.
> 3.  Group Policy : Preferred to automate the setting.

## Configure Windows Time Service by w32tm Command:

1. On PDC execute command : `w32tm /config /manualpeerlist:"time.windows.com,0x9" /syncfromflags:manual /reliable:yes /update`
2. On all other DC's , Member servers & Domain computers `w32tm /config /syncfromflags:domhier /update`

> When move PDC FSMO : you have to run this commands on old and new PDC.

## Configure Windows Time Service by Group Policy

We will create 2 GPO's each one with WMI filter, Open Group Policy Management console :

1. Create WMI filter name it **PDC** with value:
   `Select * from Win32_ComputerSystem where DomainRole = 5`
   this will be true only if computer is DC and have PDC FSMO.
2. Create WMI filter name it **NOT PDC** with value:
   `Select * from Win32_ComputerSystem where DomainRole <> 5`
   this will be true on all other computers other than DC with PDC FSMO.
3. Create New GPO Name it **TimeSync for PDC** and edit, goto this path:
   `Computer Configuration\Administrative Templates\System\Windows Time Service\Time Providers` double click `Configure Windows NTP Client` keep `NtpServer` as default (`time.windows.com,0x9`) and change `Type` = **NTP** , Then Enable Windows NTP Client.

4. Create New GPO Name it **TimeSync for All** and edit, goto this path:
   `Computer Configuration\Administrative Templates\System\Windows Time Service\Time Providers` double click `Configure Windows NTP Client` keep `NtpServer` as default and change `Type` = **NT5DS**, Then Enable Windows NTP Client.

5. Link each WMI filter to its GPO. In Group Policy Management select the GPO, open the **Scope** tab, and under **WMI Filtering** choose the filter from the drop-down (confirm with **Yes**):
   - GPO **TimeSync for PDC** → WMI filter **PDC**
   - GPO **TimeSync for All** → WMI filter **NOT PDC**

   Without this step both GPOs apply to the PDC, and because **TimeSync for All** is enforced it wins: the PDC gets `Type` = **NT5DS** and never syncs from the external NTP server.

6. Link GPO **TimeSync for All** to domain top level and set it to **Enforced**.
7. Link GPO **TimeSync for PDC** to `Domain Controllers` OU.

> When move PDC FSMO : Setting will correct after automate or manually group policy.
> The WMI filters are evaluated on each policy refresh, so the new PDC picks up **TimeSync for PDC** and the old one switches to **TimeSync for All** automatically.

> **Multi-domain forest:** `DomainRole = 5` matches the PDC of _every_ domain. Only the PDC of the forest root domain should sync from an external source; child-domain PDCs should use **NT5DS**. In that case link **TimeSync for PDC** only to the `Domain Controllers` OU of the forest root domain.

## Test configuration:

### PDC

1. On `PDC` force Group Policy update `Gpupdate /force`
2. Force time sync `w32tm  /resync /rediscover`
3. Check status & last sync `w32tm  /query /status` source must be `time.windows.com`
4. Check effective configuration `w32tm  /query /configuration`

### Other DC

1. On any `DC` ,force Group Policy update `Gpupdate /force`
2. Force time sync `w32tm  /resync /rediscover`
3. Check status & last sync `w32tm  /query /status` source must be the `PDC`.
4. Check effective configuration `w32tm  /query /configuration`

### Any Member server or workstation

1. On any other computer,force Group Policy update `Gpupdate /force`
2. Force time sync `w32tm  /resync /rediscover`
3. Check status & last sync `w32tm  /query /status` source must be any `DC`.
4. Check effective configuration `w32tm  /query /configuration`
