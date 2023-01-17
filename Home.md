## Järjestelmätuen Ympäristö

Palvelimet on toteutettu virtualisoituna VMWare-alustalle. Sen rakenne on seuraava:

![212892328-60ca77c0-02c6-419e-a08a-d2f98d75ce98](https://user-images.githubusercontent.com/97436967/212896270-1ecd6047-2d38-4460-96c8-a6bf25102023.png)



## JTAD1 

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään jtad1.sysmaintenance.intra ja sillä on kiinteä ip-osoite ¨192.168.196.10.

Laiteasetukset ilmenevät seuraavasta taulukosta:

l

| Asetus | Arvo |
|---|---|
RAM | 4 GB 
CPU | 4
Disk | 60GB
NetCard | Host only (VMnet 2)

Käyttöjärjestelmänä on Windows Server 2022  Standard 

Asetus | Arvo
-- | --
Device name | JTAD1
Processor | Intel(R) Core(TM) i5-9500 CPU @ 3.00GHz 3.00 GHz (4 processors)
Installed RAM | 4,00 GB
Device ID | 218211F6-E347-4415-9230-F2810133F766
Product ID | 00454-10000-00001-AA205
System type | 64-bit operating system, x64-based processor

### Asennetut roolit
Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit

1.Active Directory Domain Services

2.Domain Name Services

ADDS:n asetukset ovat seuraavat:' 
'

#
# Windows PowerShell script for AD DS Deployment
# 

#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "systemmaintenance.intra" `
-DomainNetbiosName "SYSTEMMAINTENAN" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true


AD-asennus luo myös DNS-palvelimen siihen lisätään forwarder-astukset luokan DNS-palvelimiin


