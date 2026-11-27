# Eviction Strategies Tool Playbook

**Title**: Salt Typhoon  
**Template**: no template used  
**Created**: 2026\-11\-27T16:23:17\.963Z  
**Updated**: 2026\-11\-27T16:23:17\.963Z  
**Version**: 1

## Techniques & Mappings

|**Technique**|**Confidence**|**Mapped Countermeasures**|
|---|---|---|
|T1190: Exploit Public-Facing Application|suspected|CM0037, CM0106, CM0148, CM0149|
|T1552.001: Unsecured Credentials: Credentials In Files|suspected|CM0003|
|T1110.002: Brute Force: Password Cracking|suspected|CM0028|
|T1136: Create Account|suspected|CM0044, CM0133|
|T1556: Modify Authentication Process|suspected|CM0003|
|T1572: Protocol Tunneling|suspected|CM0010, CM0025, CM0042, CM0062, CM0065|
|T1020.001: Automated Exfiltration: Traffic Duplication|suspected||
|T1685: Disable or Modify Tools|suspected||
|T1199: Trusted Relationship|suspected|CM0034, CM0121, CM0123, CM0134, CM0145|
|T1078: Valid Accounts|suspected|CM0020, CM0025, CM0034, CM0042, CM0043, CM0044, CM0060, CM0063, CM0080, CM0084, CM0092, CM0104, CM0112, CM0114, CM0118, CM0122, CM0124, CM0125, CM0126, CM0128, CM0133, CM0135, CM0136, CM0145, CM0153|
|T1098: Account Manipulation|suspected|CM0044, CM0059, CM0064, CM0065, CM0076, CM0111, CM0124, CM0136, CM0153, CM0156|
|(Additional Countermeasures)|\-||

## Countermeasures

### CM0037 : Enable Geolocation\-based Traffic Filtering

#### Details

* **ID:** CM0037
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Network Operations (IO-WRL-004)
* **Skills & Knowledge:** Network administration; geolocation filtering and firewall policy

#### Intended Outcome

Enabling geolocation-based traffic filtering restricts adversary
reconnaissance and initial access from geographic regions of concern.

#### Introduction

Remote access logins and interactions from foreign nations into organizations network can be restricted using a number of methods depending on the specific requirements and available resources. Next-generation firewalls, content delivery networks (CDN), proxy servers, DNS services, and web application firewalls (WAFs) can all be configured to block traffic from specific regions based on geolocation. User identity management services can also be configured to block logins from specific geographic regions.

By blocking incoming requests from specific countries, a security operation center (SOC) may be able to optimize their network defenses by denying countries that perpetrate large amounts of low-level, automated
network probing.

#### Preparation

- Confirm with business leadership that implementing the desired geo-block will not prevent critical business activities from taking place.

#### Risks

- This countermeasure may have impacts that disrupt operations. For example, implementing geolocation traffic filtering may result in false-positives and blocking legitimate traffic, particularly if users apply VPN solutions before connecting into the network. 
- Geo-blocking will impair any legitimate interactions with entities in the blocked region.
- There may be legal restrictions on geo-blocking in certain regions, particularly within the European Union.

#### Guidance

Blocking Outgoing Requests to Specific Countries

- If suspicious outbound traffic to a country of concern is discovered, investigate, and activate response measures according to the incident response plan.
- Consider implementing deny-all rules restricting outbound traffic to only approved countries or block outbound connections to countries deemed particularly high-risk.
- Consider implementing deception practices for externally facing systems accessible from specific regions of concern to enhance situational awareness and inform security operations.
- Monitor and investigate outgoing traffic from DMZ servers to suspicious geographic locations, particularly if a web application or network service is unlikely to have users located abroad.
- Consider implementing blocking and alerts on "impossible to travel" traffic - whereby a user logs in from multiple IP addresses that are geographically distant within the same time frame.

A variety of 3rd-party services, including user identity management, CDNs, and next-generation firewalls, provide support for geo-blocking. For instructions on establishing conditional access policies and geo-blocking, SOCs and network operation centers (NOCs) should consult vendor documentation used by their organization.

#### References

- Geoblocking Best Practices: When Geoblocking Is (and Isn't) Useful | <https://www.itprotoday.com/cloud-security/geoblocking-best-practices-when-geoblocking-is-and-isn-t-useful>
- NSA and CISA Recommend Immediate Actions to Reduce Exposure Across Operational Technologies and Control Systems | <https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-205a>
- Q&A - Regulation on addressing unjustified geo-blocking | <https://www.ecommerce-europe.eu/wp-content/uploads/2019/03/Geo-blocking-QA.pdf>

### CM0106 : Eliminate Web Shells

#### Details

* **ID:** CM0106
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Eliminate
* **Status:** Active
* **Nice Work Role:** Incident Response (PD-WRL-003)
* **Skills & Knowledge:** Web server incident response; web shell identification and removal, artifact analysis, digital forensics

#### Intended Outcome

Eliminating web shells removes malicious code from vulnerable web servers that enable initial access and persistence.

#### Introduction

A web shell is malicious code that is written to a vulnerable web server. 
Adversaries typically exploit server misconfigurations or software vulnerabilities to deploy web shells. Web shells provide adversaries with a foothold that enables them to execute commands, exfiltrate data, and upload additional files to expand access beyond the initial point of access.

#### Preparation

-	Verify that plans, procedures, and authorities are in place to enable rapid containment and eradication of adversary from the compromised server. 
-	Take steps to prepare for the operational interruptions incurred by taking a web server offline.

#### Risks

-	Eliminating web shells may require down-time and thus disrupt the availability of the compromised web server.  
-	Web shells are often used to achieve initial access and/or persistence. Additional tools, e.g. malware, are often deployed to enable the adversary to further compromise the environment. As such, additional countermeasures may be required to fully contain and eradicate the adversary from the compromised environment.

#### Guidance

##### Detecting Web Shells

The following detection logic should be considered components of a broader defense-in-depth strategy, not stand-alone solutions. 

- Compare files on web server with a known-good version. [Windiff](https://learn.microsoft.com/en-us/troubleshoot/windows-client/shell-experience/how-to-use-windiff-utility) is a tool developed by Microsoft for file and directory comparison. Another option to consider is [dirChecker](https://github.com/nsacyber/Mitigating-Web-Shells/blob/master/dirChecker.ps1) by NSA Cyber.  
- Detect anomalous user agents, referrer headers, and IP Addresses in web server logs. This detection logic is likely to result in a high rate of false positives and should be continually monitored and refined.     
- Detect host-based artifacts for common web shells. Consider using a security scanning tool like [YARA](https://github.com/virustotal/yara/) and the [core web shell detection signatures](https://github.com/nsacyber/Mitigating-Web-Shells/blob/master/core.webshell_detection.yara)
- Detect network-based artifacts for common web shells.  
- Detect unexpected network flows.

##### Eliminating Web Shells

-	Isolate the compromised web server to reduce the likelihood of lateral movement.
-	Preserve artifacts to enable further analysis. 
    - Disk and memory artifacts.
    - Logs (operating system, web application, access, error, web application firewall, reverse proxy, content delivery network, DMZ firewall, and database logs).
-	Delete the web shell.
-	Change passwords for the web administrator, database user, hosting account, and remote access (FTP, SSH, etc.)
-	Investigate the underlying vulnerability/cause of the breach.
-	Restore from clean backup.
-	Having identified the underlying vulnerability / misconfiguration that led to the breach remediate by patching and hardening the web application and/or web server.

#### References

- Mitigating Web Shells | <https://github.com/nsacyber/Mitigating-Web-Shells>
- Threat Actors Exploit Multiple Vulnerabilities in Ivanti Connect Secure and Policy Secure Gateways | <https://www.cisa.gov/sites/default/files/2024-02/AA24-060B-Threat-Actors-Exploit-Multiple-Vulnerabilities-in-Ivanti-Connect-Secure-and-Policy-Secure-Gateways_0.pdf>
- Web Shells: Types, Mitigation & Removal | <https://blog.sucuri.net/2024/04/web-shells.html>
- Ghost in the Shell: Investigating Web Shell Attacks | <https://www.microsoft.com/en-us/security/blog/2020/02/04/ghost-in-the-shell-investigating-web-shell-attacks/>
- How to use Windiff.exe | <https://learn.microsoft.com/en-us/troubleshoot/windows-client/shell-experience/how-to-use-windiff-utility>
- dirChecker.ps1 | <https://github.com/nsacyber/Mitigating-Web-Shells/blob/master/dirChecker.ps1>
- YARA | <https://github.com/virustotal/yara/>
- YARA rules for detecting common web shells | <https://github.com/nsacyber/Mitigating-Web-Shells/blob/master/core.webshell_detection.yara>

### CM0148 : Disable Cisco Open NX\-OS Guest Shell

#### Details

* **ID:** CM0148
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Network Operations (IO-WRL-004)
* **Skills & Knowledge:** Cisco NX-OS administration; Guest Shell removal and device hardening

#### Intended Outcome

Disabling the Cisco NX-OS Guest Shell prevents adversaries from abusing the guest shell to maintain persistent access to a compromised environment.

#### Introduction

The Cisco NX-OS Guest Shell is a Linux-based container that is pre-installed on Cisco switches. The Guest Shell enables network admins to access the network over Linux network interfaces, the switch's boot flash, volatile tmpfs, CLI, host file system, and NX-API REST. Network admins can use the NX-OS Guest Shell to install and run python scripts and 32/64-bit Linux applications.

Adversaries have abused the NX-OS guest shell to achieve initial access and persist in compromised environments. The intent of this countermeasure is to present options for disabling the NX-OS guest shell and revoke persistent access enabled by its abuse.

#### Preparation

- Guest shell is supported on Cisco Nexus Series 3000 and 9000 (starting with the 7.0(3)F3(1) release).
- The guest shell is enabled by default on this series of switches.
- Only Network Administrators can access the guest shell by default. As such, you will require Network Administrator privileges to implement this countermeasure.
- If an adversary has accessed the guest shell, identify the account and/or credentials used to authenticate. To contain the adversary, identify where these credentials have been used and revoke them.
- Backup the running configuration before making changes or reloading a new image.
- Ensure the new NX-OS image is compatible with the switch.

#### Risks

- Guest shell can be used to build applications, automate tasks, troubleshoot, and conduct logging and tracing. If the organization is depended on the functionality afforded by the guest shell, disabling it can result in operational disruption. To minimize the likelihood of this risk, consider the extent to which the organization employs the guest shell and identify alternative options for accomplishing the same tasks.

#### Guidance

Reload a Cisco NX-OS image that does not provide guest shell support
- Log in to the switch (SSH or console).
- Issue the `run guestshell` command to access the guest shell.
- Remove the guest shell: `guestshell destroy`.
- Check the current configuration: `show running-config`.
- Copy the new NX-OS image to the switch's boot flash memory: `copy tftp://[server-ip]/[image-filename] flash:`.
- Verify the image: `show file bootflash:`.
- Reload the new NX-OS image: `fast-reload [save-config] [nx-bootflash:[image-filename]]`.
- Monitor the reload for issues with the process.

#### References

- Cisco Nexus 9000 Series NX-OS Programmability Guide, Release 7.x | <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/7-x/programmability/guide/b_Cisco_Nexus_9000_Series_NX-OS_Programmability_Guide_7x/Guest_Shell.html>

### CM0149 : Temporarily Disable Cisco Open NX\-OS Guest Shell

#### Details

* **ID:** CM0149
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Network Operations (IO-WRL-004)
* **Skills & Knowledge:** Cisco NX-OS administration; Guest Shell suspension and service impact assessment

#### Intended Outcome

Restricting the Cisco NX-OS Guest Shell prevents adversaries from abusing the guest shell to maintain persistent access to a compromised environment

#### Introduction

The Cisco NX-OS Guest Shell is a Linux-based container that is pre-installed on Cisco switches. The Guest Shell enables network admins to access the network over Linux network interfaces, the switch's boot flash, volatile tmpfs, CLI, host file system, and NX-API REST. Network admins can use the NX-OS Guest Shell to install and run python scripts and 32/64-bit Linux applications.

Adversaries have abused the NX-OS guest shell to achieve initial access and persist in compromised environments. The intent of this countermeasure is to present options for temporarily restricting the NX-OS guest shell to revoke persistent access enabled by its abuse.

#### Preparation

- Guest shell is supported on Cisco Nexus Series 3000 and 9000 (starting with the 7.0(3)F3(1) release).
- The guest shell is enabled by default on this series of switches.
- Only Network Administrators can access the guest shell by default. As such, you will require Network Administrator privileges to implement this countermeasure.
- If an adversary has accessed the guest shell, identify the account and/or credentials used to authenticate. To contain the adversary, identify where these credentials have been used and revoke them.
- Backup the running configuration before making changes or reloading a new image.
- Ensure the new NX-OS image is compatible with the switch.

#### Risks

- Guest shell can be used to build applications, automate tasks, troubleshoot, and conduct logging and tracing. If the organization depends on the functionality afforded by the guest shell, restricting it can result in operational disruption. To minimize the likelihood of this risk, consider the extent to which the organization employs the guest shell and identify alternative options for accomplishing the same tasks.

#### Guidance

##### Temporarily Disable

The `guestshell disable` command disables and shuts down the guest shell. The guest shell will remain disabled until it is re-enabled.
- Log in to the switch (SSH or console).
- Issue the `run guestshell` command to access the guest shell.
- Disable the guest shell: `guestshell disable`.

##### Destroy

The `guestshell destroy` command deactivates and uninstalls the guest shell. The guest shell will remain destroyed until it is re-enabled.
- Log in to the switch (SSH or console).
- Issue the `run guestshell` command to access the guest shell.
- Destroy the guest shell: `guestshell destroy`.

#### References

- Cisco Nexus 9000 Series NX-OS Programmability Guide, Release 7.x | <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/7-x/programmability/guide/b_Cisco_Nexus_9000_Series_NX-OS_Programmability_Guide_7x/Guest_Shell.html>

### CM0003 : Configure File and Directory Permissions

#### Details

* **ID:** CM0003
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Systems administration; file systems and access permissions

#### Intended Outcome

Configuring file and directory permissions blocks adversary privilege escalation using lax permissions.

#### Introduction

Critical system files and directories play an integral part in the
processes and functions of a system. The specific files and directories will vary by operating system. Examples include:

Windows: C:\Windows\System32\\*, C:\Windows\system.ini, C:\config.sy

Linux: /etc/\*, /sbin/\*, /bin/\*, /lib/system/\*, /boot/\*

Mac: ~/System/\*, /sbin/\*, /Library/\*, /bin/\*

#### Preparation

1. Establish and review the baseline of file permissions.
2. Ensure access to an operating system-appropriate file permission viewer.
3. Identify which files you wish to verify the permissions of, which may involve finding/creating a list of critical system files and directories.

#### Risks

- Corrupting or deleting critical system files can lead to system failures.
- Incorrect identification of a malicious permission allows the adversary to continue to operate, while incorrect identification of a legitimate permission can break legitimate functionality. A baseline of legitimate permissions for files can reduce the
likelihood of implementation errors.

#### Guidance

The Reference section lists some of the most popular tools for file permission verification and configuration (grouped by operating system). Please consult the associated manuals for usage guidance.

#### References

- Center for Internet Security (CIS) Benchmarks | <https://learn.microsoft.com/en-us/compliance/regulatory/offering-CIS-Benchmark>
- Security baselines | <https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-configuration-framework/windows-security-baselines>

##### Windows

- Find and open File Explorer | <https://support.microsoft.com/en-us/windows/find-and-open-file-explorer-ef370130-1cca-9dc5-e0df-2f7416fe1cb1>
- NTFSSecurity 4.2.4 | <https://www.powershellgallery.com/packages/NTFSSecurity/4.2.4>
- AccessChk v6.15 | <https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk>
- AccessEnum v1.35 | <https://learn.microsoft.com/en-us/sysinternals/downloads/accessenum>
- icacls | <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls>
- 4670(S): Permissions on an object were changed | <https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4670>
- Sysinternals Utilities Index | <https://learn.microsoft.com/en-us/sysinternals/downloads/>
- Description of the Windows File Protection feature | <https://support.microsoft.com/en-us/topic/description-of-the-windows-file-protection-feature-db28f515-6512-63d1-6178-982ed2022ffb>
- What is the System32 Directory? (and Why You Shouldn't Delete It) | <https://www.howtogeek.com/346997/what-is-the-system32-directory-and-why-you-shouldnt-delete-it/>
- Use the System File Checker tool to repair missing or corrupted system files | <https://support.microsoft.com/en-us/topic/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e>
- File Integrity Monitoring in Microsoft Defender for Cloud | <https://learn.microsoft.com/en-us/azure/defender-for-cloud/file-integrity-monitoring-overview>

##### Linux

- ls(1) - Linux manual page | <https://www.man7.org/linux/man-pages/man1/ls.1.html>
- stat(2) - Linux manual page | <https://www.man7.org/linux/man-pages/man2/stat.2.html>
- GNOME/Nautilus | <https://github.com/GNOME/nautilus>
- Dolphin | <https://userbase.kde.org/Dolphin>

##### MacOS

- Organize your files in the Finder on Mac | <https://support.apple.com/guide/mac-help/organize-your-files-in-the-finder-mchlp2605/mac>
- How to gain access to the System folder on your Mac? | <https://macpaw.com/how-to/access-system-folder-mac>

### CM0028 : Reset Service Account Passwords

#### Details

* **ID:** CM0028
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Identity administration; service accounts and password rotation

#### Intended Outcome

Resetting service account passwords restricts adversary persistence and lateral movement using valid accounts.

#### Introduction

There are different types of service accounts: built-in service accounts, traditional service accounts, and managed service accounts.
Please refer to the Microsoft Service Account Selection Matrix below which provides guidance for what and when a particular service account should be used. 

| Criterion | gMSA | sMSA | Computer Account | User account |
|-----------|------|------|------------------|--------------|
| App runs on a single server | Yes | Yes. Use a gMSA if possible | Yes. Use an MSA if possible | Yes. Use an MSA if possible |
| App runs on multiple servers | Yes | No | No. Account is tied to the server. | Yes. Use an MSA if possible. |
| App runs behind a load balancer | Yes | No | No | Yes. Use only if you can't use a gMSA. |
| App runs on Windows Server 2008 R2 | No | Yes | Yes. Use an MSA if possible | Yes. Use an MSA if possible |
| App runs on Windows Server 2012 | Yes | Yes. Use a gMSA if possible | Yes. Use an MSA if possible. | Yes. Use an MSA if possible. |
| Requirement to restrict service account to single server | No | Yes | Yes. Use an sMSA if possible. | No |

In summary:

-   All Service Accounts: Any Windows Desktop Operating System (preferably attached to Active Directory)
-   Windows 2008 R2 and Above:  Virtual Service Account or Standalone Managed Service Account
-   Windows 2012 and Above: Group Managed Service Account

#### Preparation

Documentation or knowledge of the purpose of the service accounts and potential impacts of a password reset is necessary to handle risks.

#### Risks

- This countermeasure can break legitimate functionality.

- Resetting Service Account passwords may cause crashes in ongoing processes that have dependencies on services that require authentication. For example, processes that depend on scheduled tasks will fail to execute due to password changes.

#### Guidance

##### Built-in Service Accounts

The accounts in this section do not have a password. Built-in service
accounts are: System Account, NetworkService Account, and
LocalService Account. These accounts do not appear in User
Management and cannot be added to groups in AD, but can be viewed in
Service Control Manager (SCM). Service Control Manager can be accessed
by pressing "Windows + R" to access the Run dialog box and entering
"services.msc".

##### Traditional Service Accounts

A "traditional" service account is a standard user account configured to
run one or more services. Administrators and users may use their account
to run services because it is quicker and more convenient. However, this
will lead to issues when trying to track down which accounts are
associated with which services. Another issue that arises is creating a
new account for each service or a group of related services. Not only is
this a tedious task, but it is also problematic if you must manage the
passwords for all of these accounts. There's also the risk of breaking
applications or services associated with the changed passwords.
Therefore, organizations set these accounts to never expire and never
update them.

A solution to counter this would be to configure a group(s) in Active
Directory that contains accounts responsible for service(s). Proper
record keeping of what services these accounts are responsible for
should be kept so planned password resets can be accompanied with
credential updates for services. Also, temporary service disruption can
be planned and accounted for. Password resets can be done through Active
Directory or by using PowerShell cmdlets.

For consideration, do not add service accounts to privileged user
groups. This would enable services to run with elevated privileges and
give an attacker the ability to escalate privileges by compromising a
service or account. Each service should have its own account for
auditing and security purposes.

##### Managed Service Accounts

Managed service accounts are designed for running services. Unique
passwords are automatically generated and changed every 30 days by
Active Directory. Interactive logon is not allowed; passwords are not
stored on the local system; and only Kerberos is used for
authentication. There are two types of managed service accounts,
standalone managed service accounts (sMSA) and group managed service
accounts.

Standalone managed service accounts (sMSAs) require windows server 2008
R2 and above. sMSAs can only run on one server; multiple services can be
run on that server. sMSAs cannot run scheduled tasks.

Group managed service accounts supersede sMSA and require Windows server
2012 or later. gMSAs can be used across multiple servers and can be used
to run scheduled tasks.

#### References

- Windows LocalSystem vs. System | <https://serverfault.com/questions/168752/windows-localsystem-vs-system>
- Secure on-premises computer accounts with Active Directory | <https://learn.microsoft.com/en-us/entra/architecture/service-accounts-computer>
- Securing on-premises service accounts | <https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/service-accounts-on-premises>
- LocalSystem Account | <https://learn.microsoft.com/en-us/windows/win32/services/localsystem-account>
- NetworkService Account | <https://learn.microsoft.com/en-us/windows/win32/services/networkservice-account>
- Local Accounts | <https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts>
- LocalService Account | <https://learn.microsoft.com/en-us/windows/win32/services/localservice-account>
- Reset-ComputerMachinePassword | <https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/reset-computermachinepassword>
- Using Managed Service Accounts (MSA and gMSA) in Active Directory | <https://woshub.com/group-managed-service-accounts-in-windows-server-2012/>
- LocalService Account | <https://learn.microsoft.com/en-us/windows/win32/services/localservice-account>

### CM0044 : Monitor Account Creation and Permission Changes

#### Details

* **ID:** CM0044
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Examine
* **Status:** Active
* **Nice Work Role:** Defensive Cybersecurity (PD-WRL-001)
* **Skills & Knowledge:** Security monitoring; account creation and privilege changes

#### Intended Outcome

Monitoring account creation and permission changes detects adversary
persistence and privilege escalation using valid accounts.

#### Introduction

Threat actors will often create a local or domain account to maintain
persistence in an environment. Additionally, account takeover is often
followed by privilege escalation, so auditing known accounts for
elevated privileges is necessary.

#### Preparation

This mitigation is applicable to multiple platforms at both the local
and domain level. Administrators should not use this mitigation as
prescriptive guidance, but rather descriptive guidance. The examples
herein refer to the Windows operating system, but the context is
applicable to other environments with minor changes.

#### Risks

- New or undocumented accounts may be valid; deleting them may cause operational disruption.

#### Guidance

##### Permissions

Once an adversary has access to an account, they will likely try to
elevate their privileges. During an audit, check user SIDs and map to a
baseline configuration file for users. Users whose SIDS equal System or
Admin level without being a known Administrator or Service account
should be flagged for further review. A deeper inspection would be to
check to see if users are running binaries, programs or processes with
elevated privileges.

##### Creations

Adversaries may also create their own rogue account in order to maintain
persistent access to an environment. Compare "known users" with users
present in an environment and flag unknown users.

##### Incident Response

During an ongoing incident, check for recently created accounts on local
systems and in a domain. Compare accounts to a secure baseline,
on-boarding documentation, etc. Suspicious accounts should be disabled
and further investigated for activity performed on systems within the
network. Moreover, current accounts that are performing actions outside
of the scope of the account type should be disabled. The relative
identifier which is the last number of the SID can indicate at what
level an account is running. For example, 512 is the identifier for a
user belonging to the Domain Admins group. Accounts that should not
belong in this group should be disabled and further investigated.
Lastly, Microsoft's EventViewer is an excellent tool for auditing
accounts.

#### References

- Security Identifiers | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers>
- Security principals | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-principals>
- Active Directory security groups | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups>
- Active Directory accounts | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-default-user-accounts>
- Audit User Account Management | <https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-user-account-management>

### CM0133 : Reset Access Control Lists to Default Values

#### Details

* **ID:** CM0133
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Systems administration; access control lists and permission restoration

#### Intended Outcome

Resetting Access Control Lists (ACLs) to default values blocks or restricts an adversary's attempts at persistence, privilege escalation, and defense evasion using created accounts or modified permissions.

#### Introduction

ACLs dictate what users or roles can access what resources, and adversaries may modify them to gain further unauthorized access. For example, an adversary can modify an ACL to add an adversary-owned account to a privileged group, facilitating persistent privileged access to the environment that a password reset may not eliminate.

#### Preparation

- Audit access control policies for the organization.
- Identify default access control settings for roles, users, and services in the environment or locate Microsoft's default access permission list.
- Ensure event logging is enabled.

#### Risks

- Organizations that had not updated their ACL policies may have to revert to a prior, documented default and some users may lose access to resources needed for their work. Reset ACLs during off hours and update resulting roles and permissions as necessary.

#### Guidance

Microsoft provides a list of default access permissions for different user groups and roles. 

- Audit role permissions to ensure expected values.
- Audit user and group assignments to ensure expected values.
- If necessary, delete existing groups, create new groups with appropriate roles and permissions, and re-assign users.
	- In the Microsoft Entra admin center, navigate to `Identity > Groups > All groups` and select `New group`.
	- Select or fill in appropriate settings such as group name and description. 
	- Switch `Microsoft Entra roles can be assigned to the group` setting to `yes` and add appropriate roles. 
	- Add users to the group. 
- Monitor for access control permission changes: configure central access policy monitoring for files and directories.
	- In the Group Policy management console, navigate to `Computer Configuration > Security Settings > Advanced Audit Policy > Policy Change > Audit Authorization Policy Change`.
	- In the `Configure the following audit options`, select all desired options ("Success" or "Failure" or both). 
	- Watch for event logs with ID 4913. 
- To monitor for changes to specific files or directories:
	- Sign in as an administrator on machine containing the file or directory. 
	- Select file/directory's `Properties > Security > Advanced > Auditing` tab, then select `Continue`. 
	- Add the appropriate service principal, then select permissions to audit in the `Auditing Entry for` dialog box. 
	- Update policy with the `gpupdate /force` command.

#### References

- How Access Control Works in Active Directory Domain Services | <https://learn.microsoft.com/en-us/windows/win32/ad/how-access-control-works-in-active-directory-domain-services>
- What are the default user permissions in Microsoft Entra ID? | <https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions>
- Manage Microsoft Entra groups and group membership | <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups>

### CM0010 : Enable Internet Protocol \(IP\) Address Allowlists

#### Details

* **ID:** CM0010
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Network Operations (IO-WRL-004)
* **Skills & Knowledge:** Network administration; IP allowlists and firewall rules

#### Intended Outcome

Enabling Internet Protocol (IP) address allowlists restricts adversary
initial access and command and control using unverified IP addresses.

#### Introduction

There are numerous open-source and commercially available solutions for
IP allowlisting.

#### Preparation

No Preparation content identified.

#### Risks

- This countermeasure may block legitimate activity.
- IP allowlisting risks blocking legitimate and/or mission essential connections.

#### Guidance

On the host

- Check the firewall (Windows, UFW, etc.) for the presence of specific IP addresses for whitelisting.
- If not present, create an inbound rule for specifically approved IP addresses. 

On the Enterprise

- Maintain a list of allowed IP addresses.
- Import the allowlist into the endpoint detection/protection solution or via the main firewall.
- Process requests for adding new IP addresses to the allowlist.

#### References

- Security - Firewall | <https://ubuntu.com/server/docs/firewalls>
- iptables(8) - Linux man page | <https://linux.die.net/man/8/iptables>
- How to Add IP Address in Windows Firewall | <https://web.archive.org/web/20240616112618/https://www.oryon.net/knowledge-base/article/how-to-add-ip-address-in-windows-firewall/>
- Uncomplicated Firewall | <https://wiki.archlinux.org/title/Uncomplicated_Firewall>

### CM0025 : Disable Remote Desktop Protocol \(RDP\)

#### Details

* **ID:** CM0025
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Windows administration; RDP and remote access controls

#### Intended Outcome

Disabling the Remote Desktop Protocol (RDP) blocks adversary initial
access and lateral movement using RDP.

#### Introduction

RDP, also known as terminal services, allows users to remotely connect
from one computer to another. This countermeasure disables RDP, but if
RDP is needed, it should be made accessible to users via a secure
virtual private network (VPN) connection after authenticating via
multi-factor authentication (MFA) or through a zero-trust remote access
gateway. Furthermore, if RDP access cannot be disabled, security teams should 
rotate RDP passwords and eliminate systems running RDP where possible.

#### Preparation

- Assess the impact to operations if RDP is disabled or restricted.
- Conduct risk assessment to understand whether potential disruption outweighs consequences of continued adversary access.

#### Risks

- This countermeasure can break legitimate functionality.
- Disabling RDP can disrupt legitimate business functions.

#### Guidance

- By default, RDP communicates over port 3389. System administrators should consider blocking RDP for all users that don't belong to specific approved security groups.
- RDP can be disabled via GPO or on specific hosts via PowerShell and the Windows Firewall.

#### References

- Ransomware Protection and Containment Strategies: Practical Guidance for Endpoint Protection, Hardening, and Containment | <https://cloud.google.com/blog/topics/threat-intelligence/ransomware-protection-and-containment-strategies/>
- Integrate your Remote Desktop Gateway infrastructure using the Network Policy Server (NPS) extension and Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-nps-extension-rdg>
- Configure remote access client account lockout | <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/configure-remote-access-client-account-lockout>
- Remote Desktop Services must be configured with the client connection encryption set to the required level. | <https://stigviewer.com/stig/windows_10/2020-06-15/finding/V-63741>
- Establishing a Baseline for Remote Desktop Protocol | <https://cloud.google.com/blog/topics/threat-intelligence/establishing-baseline-remote-desktop-protocol/>
- Deny log on through Remote Desktop Services | <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/deny-log-on-through-remote-desktop-services>

### CM0042 : Restrict Remote Desktop Protocol \(RDP\)

#### Details

* **ID:** CM0042
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Windows administration; RDP configuration and access controls

#### Intended Outcome

Restricting the Remote Desktop Protocol (RDP) restricts adversary initial access and lateral movement using RDP.

#### Introduction

RDP, also known as terminal services, allows users to remotely connect from one computer to another. This countermeasure restricts RDP. When RDP is needed, it should be made
accessible to users via a secure virtual private network (VPN) connection after authenticating via multi-factor authentication (MFA) or through a zero-trust remote access gateway.

#### Preparation

- Estimate the impact of disabling RDP on business and sysadmin operations.
- Conduct a risk assessment with network owners and system administrators to understand whether potential short-term disruption outweighs the consequences of continued adversary access.

#### Risks

- This countermeasure may have impacts that disrupt operations.
- Restricting RDP may disrupt legitimate operations that require the protocol.
- If lockouts are enforced, an attacker can create a denial of service condition.

#### Guidance

##### Rotate Passwords for RDP

- Limit RDP access by role-based access control and restrict to users that belong to a common security group.
- If user accounts with RDP access were compromised, rotate passwords associated with remote service logins.

##### Disallow Administrative Accounts from Leveraging RDP on External-facing Systems

- Administrative accounts should be prohibited from interfacing with servers using RDP. 

##### Enforce Account Lockouts

- Degrade the adversary's ability to brute force an RDP login by configuring account lockouts. 
    - For Windows Authentication on remote server access, manually edit the remote access lockout settings in the remote access server's registry. For RADIUS, configure the registry on the Internet Authentication Server (IAS).
- Note that an attacker will still possess the ability to create a denial-of-service condition that intentionally locks out user accounts if lockouts are enforced. 
- Audit RDP Connection Logs. For example, the open source tool RdpMon can be used to show real-time and past RDP connections.

#### References

- Ransomware Protection and Containment Strategies: Practical Guidance for Endpoint Protection, Hardening, and Containment | <https://cloud.google.com/blog/topics/threat-intelligence/ransomware-protection-and-containment-strategies/>
- Integrate your Remote Desktop Gateway infrastructure using the Network Policy Server (NPS) extension and Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-nps-extension-rdg>
- Configure remote access client account lockout | <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/configure-remote-access-client-account-lockout>
- Remote Desktop Services must be configured with the client connection encryption set to the required level | <https://stigviewer.com/stig/windows_10/2020-06-15/finding/V-63741>
- Establishing a Baseline for Remote Desktop Protocol | <https://cloud.google.com/blog/topics/threat-intelligence/establishing-baseline-remote-desktop-protocol/>
- Deny log on through Remote Desktop Services | <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/deny-log-on-through-remote-desktop-services>
- RdpMon - Server-side RDP monitoring tool | <https://github.com/cameyo/rdpmon>

### CM0062 : Monitor or Block Server Message Block \(SMB\) Protocol

#### Details

* **ID:** CM0062
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Examine, Disable
* **Status:** Active
 * **Nice Work Role:** Network Operations (IO-WRL-004)
* **Skills & Knowledge:** Network monitoring; SMB traffic and protocol filtering

#### Intended Outcome

Monitoring and/or blocking the Server Message Block (SMB) protocol detects and/or blocks adversary lateral movement and command and control using SMB.

#### Introduction

No Introduction content identified.

#### Preparation

-	Determine the extent to which SMB is used in the environment.
-	Determine the extent to which SMB has been secured in the environment.
-	Identify distinctions between legitimate and malicious SMB usage.
-	Identify opportunities for data collection.

#### Risks

-	Blocking SMB can impact the operation or functionality of systems in a domain by obstructing access to shared files, data, and/or devices.
-	To minimize the likelihood of operational disruption, continually assess the effectiveness and efficiency of monitoring, collection, and detection.  Take steps to minimize the likelihood of false positives.

#### Guidance

##### Monitor

###### Collection

-	Host-based agents should, to the extent possible, be configured to monitor files, processes, named pipes, logon sessions, network shares, network traffic, and command-line execution.  These measures could provide insight into SMB abuse.    
-	Collect host-based logs (EDR, event logs, Sysmon, etc.).  If available, consider collecting logs for process creation, file creation, named pipe creation, named pipe connection, and network connections.  Consider reviewing windows security events for process creation, remote network authentication, special logons, and network share logs.  Investigate instances of process execution from admin shares and file write on admin shares. 

###### Detection

-	Consider implementing detection logic that monitors for the following 3 conditions within a 10-minute period:
    -   Successful logon event
    -   A process launches in the ADMIN$ path on a remote host
    -   A file share being opened repeatedly

##### Block

-	Restrict or block all SMB communication between workstations to limit the likelihood of abusing the protocol to move laterally.  
-	Restrict or block SMB communications from workstations to servers where the business need for the protocol does not exist.

#### References

- Restricting SMB Based Lateral Movement in a Windows Environment | <https://blog.palantir.com/restricting-smb-based-lateral-movement-in-a-windows-environment-ed033b888721>
- Offensive Lateral Movement | <https://posts.specterops.io/offensive-lateral-movement-1744ae62b14f>
- Detecting Malicious C2 Activity - SpawnAs & SMB Lateral Movement in CobaltStrike | <https://dansec.medium.com/detecting-malicious-c2-activity-spawnas-smb-lateral-movement-in-cobaltstrike-9d518e68b64>
- SMB/Windows Admin Shares | <https://redcanary.com/threat-detection-report/techniques/windows-admin-shares/>

### CM0065 : Isolate Endpoints from Network

#### Details

* **ID:** CM0065
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Incident Response (PD-WRL-003)
* **Skills & Knowledge:** Endpoint/network administration; host isolation and containment

#### Intended Outcome

Isolating an endpoint from the network blocks adversary initial access, lateral movement, and command and control to and from the host on a network.

#### Introduction

An endpoint is any physical or virtual device or node on a network which is the ultimate destination of communications encompassing laptops, desktops, workstations, smartphones, servers, IoT devices, virtual machines, and other computing devices linked within an enterprise environment. 

Adversaries that compromise an endpoint can perform a range of techniques to accomplish their objectives. By isolating a compromised endpoint, responders will be able to contain an incident by preventing the threat from issuing C2 commands and/or moving laterally across a network.  Endpoint isolation can further disrupt or otherwise limit additional network-centric activities ranging from discovery, collection, and exfiltration - although automated actions that do not require real-time communication with the adversary may still occur.

#### Preparation

-	Ensure plans, procedures, and authorities are in place to enable rapid containment of compromised endpoints. 
-	This countermeasure requires effective asset management and assumes use of endpoint management software or endpoint detection and response (EDR).
-	Having backups or redundant devices available to replace the compromised endpoint will mitigate the likelihood of operational interruption.

#### Risks

- Isolating critical endpoints may disrupt important business operations. Responders should factor in potential operational impacts into their decision-making process.

#### Guidance

Software solutions (e.g. CrowdStrike, Defender for Endpoint, SentinalOne, etc.) may be used to quickly segregate endpoints from the rest of the network. Alternately, teams may configure endpoint solutions to automatically isolate devices via workflows or playbooks under circumstances that warrant immediate containment. 

In some cases, system administrators may want to consider either logically segregating virtual separation or physical disconnection from the network.

While the steps to perform endpoint isolation vary depending on the circumstances of the incident, the characteristics of the network, and the options available to the organization, the following general steps are as follow:

-	Identify compromised endpoint(s)
-	Understand the compromised endpoint(s) purpose to assess the potential for operational impact
    -   Identify the type of endpoint (mobile device, workstation, server, etc.)
    -   Determine the endpoint's function (desktop, web server, application server, etc.)
    -   Identify to whom the endpoint is assigned and the individual's role (business function, administrator, c-suite/leadership, etc.)
-	Isolate the endpoint(s) from the network
    - As part of isolation, responders may freeze system processes and prevent user interaction and perform a forensic capture of the device.    
-	Investigate and eradicate the threat
-	Prioritize recovery according to endpoint criticality
-	Redeploy in a phased approach
-	Monitor restored endpoints for persistent malicious activity

#### References

- IR in focus: Isolating & containing a confirmed threat | <https://redcanary.com/blog/incident-response/ir-containment-isolation/>
- Endpoint Isolation | <https://thewatchman.pro/endpoint-isolation/>

### CM0034 : Identify and Block Suspicious Hosts

#### Details

* **ID:** CM0034
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable, Examine
* **Status:** Active
* **Nice Work Role:** Defensive Cybersecurity (PD-WRL-001)
* **Skills & Knowledge:** Network/security monitoring; host identification and blocking

#### Intended Outcome

Identifying and blocking suspicious hosts restricts adversary initial
access and privilege escalation from malicious hosts.

#### Introduction

No Introduction content identified.

#### Preparation

- Take inventory of all hosts and services on the network.
- Establish a baseline of normal activity to more accurately detect suspicious and irregular events.
- Commercially solutions are available to identify and block suspicious hostnames. Determine which solution(s) will satisfy environmental requirements.

#### Risks

- This countermeasure may have impacts that disrupt operations.
- The anomaly detection or intrusion prevention system may identify legitimate hosts as suspicious.

#### Guidance

Identifying suspicious hostnames can be achieved through a combination of these tools and techniques:

- Network Monitoring Tools
    - Leverage network monitoring tools to identify suspicious hostnames by way of anomalous network activity or unauthorized connections. 
- Security Information and Event Management (SIEM) System
    - Use a SIEM to collect, aggregate, and analyze all available log data to identify suspicious hostnames and abnormal activity.  
- Host Discovery and Port Scanning
    - Use a host discovery or port scanning tool to take inventory of hosts and open ports.  Use this information to determine if a host and/or port is legitimate.

#### References

- Network Monitoring Tools | <https://www.manageengine.com/network-monitoring/network-monitoring-tools.html>
- Top 10 Network Behavior Anomaly Detection Tools in 2022 | <https://www.spiceworks.com/tech/networking/articles/network-behavior-anomaly-detection-tools/>
- What is SIEM? | <https://www.ibm.com/topics/siem>
- 6 Best Network Discovery Tools - What is Network Discovery | <https://www.dnsstuff.com/network-discovery-tools#what-is-network-discovery>

### CM0121 : Enable Managed Domain Authentication

#### Details

* **ID:** CM0121
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Microsoft Entra Domain Services administration; managed domains and authentication

#### Intended Outcome

Enabling managed domain authentication blocks or prevents abuse of legacy authentication methods or misconfigured domain infrastructure to achieve initial access or persistence.

#### Introduction

Microsoft provides managed domains via Entra Domain Services, providing services such as Lightweight Directory Access Protocol (LDAP) and Kerberos authentication and manages domain controllers in the cloud. This takes strain off of an organizations system administrators because Microsoft takes over managing and creating required resources. It also allows organizations to move legacy applications to a cloud domain from an on-premises active directory (AD) without having to manage their own cloud-based domain controllers. Domain services integrates with an existing Microsoft Entra tenant (previously Azure AD) and allows users to sign into applications and services with those credentials; authentication is handled via Azure AD, or Entra. 

Domain Services does not store credentials in plaintext or hashes in a format compatible with authentication protocols like Kerberos or NT LAN Manager (NTLM) by default. For users to authenticate using their existing credentials, Domain Services need to be enabled with the tenant.

Attackers can abuse legacy applications that don't support modern authentication methods to gain access to resources or user accounts. Self-managed domains may also be misconfigured or resources may not be properly managed, allowing attackers to gain access and potentially escalate their privileges.

#### Preparation

- Ensure proper licensing and certificates are present in the environment. An active Azure subscription and associated Entra tenant are needed to use Microsoft Entra Domain Services. 
- Ensure that account used to enable and synchronize authentication has Application Administrator, Groups Administrator, and Domain Services Contributor roles in the tenant.

#### Risks

- Users must reset their passwords for the proper hashes to be stored by Entra Domain Services. Consider alerting users to the password changes to avoid help desk calls. 
- When associating an Azure subscription to a tenant, users who were assigned roles using Azure Role-Based Access Control (RBAC), service administrators and co-administrators will lose access. 
- This process is elaborate and resource-intensive, which may introduce additional risks or downtime during remediation of an incident. Moving to a managed domain may be a task for after adversary eviction.

#### Guidance

##### Set up Domain Services (if not already set up)

- Associate Azure subscription with Microsoft Entra tenant.
- In the Microsoft Entra admin center, navigate to `Domain Services > Microsoft Entra Domain Services > Create Microsoft Entra Domain Services`.
- Select Azure subscription and resource group to be associated with the domain. Specify a Domain Name Server (DNS) name. 
- Choose Azure region for the managed domain and an appropriate SKU (can be changed later; if unsure, default to "Standard").
- Select "Review + create". All users in Microsoft Entra ID (formerly called Azure AD) will be synchronized into the managed domain. 

##### Set up credential synchronization with Microsoft Entra ID

The process for synchronizing credentials is different for users in the cloud versus users in the on-premises directory. Ensure that synchronization is set up for all user groups.

- For cloud users, expire all passwords to force resets on log-in.
- For on-premises users, enable synchronization using the Synchronization Service in Microsoft Entra Connect. Repeat for each AD forest in the environment.

#### References

- What is Microsoft Entra Domain Services? | <https://learn.microsoft.com/en-us/entra/identity/domain-services/overview>
- Tutorial: Create and configure a Microsoft Entra Domain Services managed domain | <https://learn.microsoft.com/en-us/entra/identity/domain-services/tutorial-create-instance>
- How objects and credentials are synchronized in a Microsoft Entra Domain Services managed domain | <https://learn.microsoft.com/en-us/entra/identity/domain-services/synchronization>

### CM0123 : Remove Malicious Domain Trust from Tenant

#### Details

* **ID:** CM0123
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Eliminate
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Identity administration; domain trust relationships and malicious trust removal

#### Intended Outcome

Removing malicious domain trusts from the tenant prevents an adversary from achieving initial access or performing discovery by abusing trusted domains.

#### Introduction

A domain trust is a bridge between two separate domains or forests that allows users from the two domains to access shared resources by allowing authentication traffic to flow between them. Trust relationships between domains allow the requested domain to see the requestor as a service, and not validate the user asking for access as vigorously (it trusts the domain that issued the referral). 

Many organizations still maintain trusts established years ago, which opens them up to adversaries who may compromise external trusted domains. Adversaries often leave implants and malicious code in the often less-secure trusted domains for future re-compromise instead of leaving traces in the main target domain. Domain trusts also allow adversaries to move laterally between domains via compromised accounts, escalating their privileges until they reach their target.

#### Preparation

- Enumerate all trusts in the current domain, including trusts that the trusted domains have; create a map of domain trusts.
- Audit resources provided by domain trusts. 
- Ensure the account performing domain trust operations has at least Domain Administrator permissions.

#### Risks

- Removing domain trusts may cause users to lose access to shared resources. Consider auditing resources provided by a shared trust and weighing risk of continued trust versus recompromise.

#### Guidance

##### Remove Domain Trust from On-Premises Domains

- On a management workstation for the domain, navigate to `Start > Administrative Tools > Active Directory Domains and Trusts`.
- Select the domain name, then navigate to `Properties > Trusts`.
	- To remove incoming trusts, select `Domains that trust this domain (incoming trusts)`, select the trust, and select `Remove`.
	- To remove outgoing trusts, select `Domains trusted by this domain (outgoing trusts)` select the trust, and select `Remove`.

##### Remove Domain Trust from Domain Services

- In the Microsoft Entra admin center, navigate to `Microsoft Entra Domain Services` and select the domain.
- Select `Trusts`, select the appropriate trust to remove, and select `Remove`. A password may be required. 

##### Monitor for Domain Trust Enumeration Techniques

- Process calls to BloodHound or SharpHound.
- .NET scripts containing `([System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()).GetAllTrustRelationships()` or `([System.DirectoryServices.ActiveDirectory.Forest]::GetCurrentForest()).GetAllTrustRelationships()`.
- Win32 API calls containing `DsEnumerateDomainTrusts()`.
- Process command lines containing `objectClass=trustedDomain` or `Get-DomainTrust`.

#### References

- A Guide to Attacking Domain Trusts | <https://harmj0y.medium.com/a-guide-to-attacking-domain-trusts-ef5f8992bb9d>
- How Domain and Forest Trusts Work | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc773178(v=ws.10)>
- How trust relationships work for forests in Active Directory | <https://learn.microsoft.com/en-us/entra/identity/domain-services/concepts-forest-trust>
- Trust Technologies | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc759554(v=ws.10)>
- Remove a Trust | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc771137(v=ws.11)>
- Tutorial: Create a two-way forest trust in Microsoft Entra Domain Services with an on-premises domain | <https://learn.microsoft.com/en-us/entra/identity/domain-services/tutorial-create-forest-trust>

### CM0134 : Audit Federated Systems Trust Settings

#### Details

* **ID:** CM0134
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Examine
* **Status:** Active
* **Nice Work Role:** Technology Program Auditing (OG-WRL-016)
* **Skills & Knowledge:** Identity security assessment; federation trust settings and permission auditing

#### Intended Outcome

Auditing federated systems trust settings prevents an adversary's attempts at initial access, lateral movement, and persistence by abusing permissions or misconfigurations of federated trusts.

#### Introduction

A federated trust between two or more entities allows them to accept credentials from each other and grant users in both entities access to specific resources (can be calendars, files, etc.), or to enable single sign-on (SSO) for web services. 

Adversaries may edit trust settings to gain access to systems within the trust network, and then further abuse native Microsoft functionality to remain undetected in an environment. Additionally, they can move laterally from a compromised tenant to any other tenants within the trust network.

#### Preparation

- Identify all federated systems and services in the environment. 
- Identify policies for access permissions and expected trust settings for each trust. 
- Ensure there is enough storage for audit logs.

#### Risks

- Removing trusts or decreasing access permissions between trusted entities may cause some users to lose access to resources they need to perform their jobs. Consider what recourses a trust grants and what users may need to access those resources, and weigh the risks of compromise against costs to business operations.

#### Guidance

In most environments, federated trust settings will be updated infrequently and should not cause a large amount of logs. Mandiant provides an auditing script to enumerate all domains, including unverified domains and those configured for federation. The script is available on their GitHub at <https://github.com/mandiant/Mandiant-Azure-AD-Investigator>.

##### Check Trust Settings

- Audit all federated domains and ensure that permissions and settings are set to expected values. 
	- Enumerate all domains.
	- Remove suspicious or unexpected entries.

##### Monitor Changes to Settings

- Configure Microsoft Entra audit logs for an Azure Log Analytics Workspace.
- Create alerts to trigger based on the log query. An example query is provided below:

	```
	AuditLogs 
	| extend TargetResource = parse_json(TargetResources) 
	| where ActivityDisplayName contains "Set federation settings on domain" or ActivityDisplayName contains "Set domain authentication" 
	| project TimeGenerated, SourceSystem, TargetResource[0].displayName, AADTenantId, OperationName, InitiatedBy, Result, ActivityDisplayName, ActivityDateTime, Type
	```
    
- Add action group to ensure notification when alerting conditions are met. 
- Monitor any changes to the `signingCertificate` attribute. Changing the attribute may temporarily disable authentication, making the attack visible to defenders. 
- Monitor for secondary or additional token-signing certificates added into the federation configuration. 
- Monitor for changes to Security Assertion Markup Language (SAML) tokens such as extended lifetime.

#### References

- Federated Trust | <https://csrc.nist.gov/glossary/term/federated_trust>
- What is federation with Microsoft Entra ID? | <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-fed>
- Monitor changes to federation configuration in your Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-monitor-federation-changes>
- Remediation and Hardening Strategies for Microsoft 365 to Defend Against UNC2452 | <https://www.mandiant.com/sites/default/files/2021-11/wp-m-unc2452-000343.pdf#page=23>

### CM0145 : Reset Interdomain Trust Account \(ITA\) Credentials

#### Details

* **ID:** CM0145
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; interdomain trust accounts and credential rotation

#### Intended Outcome

Resetting interdomain trust accounts (ITA) credentials prevents an adversary's attempts at initial access and lateral movement via compromised ITA credentials.

#### Introduction

ITA are objects stored in an authenticating domain containing all the information regarding trust relationships between that domain and a trusted domain. These accounts contain trust secrets of the domains, maintained by the domain controller with the primary domain controller (PDC) Emulator Flexible Single Master Operations (FSMO) role.  

Adversaries can compromise the interdomain trust account in the trusting domain and use its password hash to authenticate in the trusted domain, even if the trust relationship does not allow such access. This process can be abused to gain access to resources on different domains in the environment.

#### Preparation

- Identify trust relationships between domains, including trust direction. 
- Identify which relationships have interdomain trust accounts, and which domains those accounts are on.

#### Risks

No Risks content identified.

#### Guidance

##### Reset ITA credentials

- In the command line interface, use the `netdom experthelp trust` command to get appropriate syntax for the NetDom tool. 
- Use provided syntax to reset the password based on domain configuration. Two examples are provided below. 
	- On parent domain: `netdom trust parent domain name /domain:child domain name /resetOneSide /passwordT:password /userO:administrator /passwordO:*`.
	- On child domain: `netdom trust child domain name /domain:parent domain name /resetOneSide /passwordT:password /userO:administrator /passwordO:*`. 
- Only run the command once; it automatically resets the password twice. 

##### Monitor for ITA hash compromise techniques

- Monitor processes and command-line parameters for evidence of mimikatz.
- Monitor for process execution of Rubeus.
- Monitor for Kerberos ticket-granting ticket (TGT) requests regarding the interdomain trust accounts.

#### References

- 6.1.6.8 Essential Attributes of Interdomain Trust Accounts | <https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/ac527b5b-0e88-48a1-8c73-497d40388d04>
- Abusing Trust Account$: Accessing Resources on a Trusted Domain from a Trusting Domain | <https://www.ired.team/offensive-security-experiments/active-directory-kerberos-abuse/abusing-trust-accountusd-accessing-resources-on-a-trusted-domain-from-a-trusting-domain>
- SID filter as security boundary between domains? (Part 7) - Trust account attack - from trusting to trusted | <https://blog.improsec.com/tech-blog/sid-filter-as-security-boundary-between-domains-part-7-trust-account-attack-from-trusting-to-trusted>
- Active Directory Forest Recovery - Reset a trust password on one side of the trust | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-trust>

### CM0020 : Disable Virtual Network Computing \(VNC\) Desktop\-sharing System

#### Details

* **ID:** CM0020
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Systems administration; VNC and remote desktop services

#### Intended Outcome

Disabling the Virtual Network Computing (VNC) desktop-sharing system
blocks adversary lateral movement using VNC.

#### Introduction

Virtual Network Computing (VNC) is a graphical desktop-sharing system
that uses the Remote Frame Buffer protocol (RFB) to remotely control
another computer, relaying keyboard and mouse input to a server from a
client. Implementers of this countermeasure can consult available documentation
for different VNC implementations (LibVNC, TightVNC, UltraVNC, RealVNC).

#### Preparation

- Identify organizational components that use the VNC system to perform remote troubleshooting, server management, and remote work and inform them that the system will be disabled.
- Ensure access to critical endpoints will remain accessible before disabling VNC, particularly if operational technology for critical infrastructure is in use.
- Coordinate with administrators to determine the extent VNC is used for administrative tasking.

#### Risks

- This countermeasure can break legitimate functionality.
- Disabling VNC will limit remote access to endpoints (follow guidelines in Preparation section).
- This countermeasure may not stop all ongoing activity.
- Disabling VNC will not prevent remote access if other means of remote access, such as RDP, are still available and unsecure.

#### Guidance

##### Kill the VNC Service

- If VNC cannot be found but is being used by the adversary, hunt for suspicious processes that may be obfuscated VNC services. For guidance, see CM0023 - Identify and Terminate Suspicious Process.

##### Block VNC traffic via Firewall

- By default, VNC uses TCP ports 5900 for the server, 5800 for browser access, and 5500 for a viewer in listening mode. Host and network inbound and outbound rules can be configured to deny VNC access.

##### Disable VNC Service via GPO

- Create a new Group Policy Object (GPO) or edit an existing GPO in the Group Policy Management Console to disable the VNC service.
- After establishing this GPO, link it to the appropriate Organizational Unit (OU) and apply the update to all relevant computers.

##### Block Execution of VNC.exe

- Third-party endpoint protection software can be used to define a rule to block the execution of vnc.exe.
- Windows Attack Surface Reduction (ASR) rules can also be used to block the execution of specific processes, including VNC.exe. For instructions on using ASR, see RM000X.

#### References

- Setting up VNC Connect for Maximum Security | <https://help.realvnc.com/hc/en-us/articles/360002253278-Setting-up-VNC-Connect-for-Maximum-Security>

### CM0043 : Monitor Permissions for User\, Service\, and Administrator Accounts

#### Details

* **ID:** CM0043
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Examine
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Identity administration; account permissions and access reviews

#### Intended Outcome

Monitoring permissions for user, service, and administrator accounts mitigates adversary privilege escalation using valid accounts.

#### Introduction

The approach, order, and speed to which organizations audit privileges will vary depending on context-specific factors such as the organization's environment, constraints, profile, and obligations or the attacker's activity within the environment. Because every incident is different, attackers are varied, and organizations diverse, an organization must consider this countermeasure in light of its specific circumstances.

#### Preparation

- Gain a thorough understanding of the user account environment.
- Ensure access to an administrator account as required by User Access Control mechanisms.
- Verify which user groups are available and confirm the specific permissions for each group; differentiate between standard user and administrator accounts.

#### Risks

- Incorrectly identifying users requiring elevated privileges as standard users may break legitimate functionality.

#### Guidance

While implementing this countermeasure, ensure close coordination between onsite/local and remote system administrators. 

##### Verify that Privilege Elevation is Disabled for Standard User Accounts

Steps to verify proper disabling of privilege elevation for standard users varies depending on the specific implementation of an organization's architecture (use of Active Directory, custom user groups deployed, etc.). The following methods can be used to confirm details regarding user accounts, including whether privilege elevation is disabled for standard users.

- Use the Windows Settings application to identify the type of account of different users that are available on the local workstation.
- Use the Computer Management tool to identify Local Users and Groups and review properties associated with users of interest. Check that the groups a user is a member of do not contain administrator level privileges or other privileges that should not be assigned to standard users.
- The Local Security Policy tool can help control certain behaviors of the User Account Control settings, including whether standard users are prompted for elevated credentials when attempting to complete an action that requires elevated privileges or whether they are denied automatically (standard users should be denied automatically). 

##### Audit Account Privileges in Active Directory

- Inventory roles and groups that possess privileged security levels in the environment.
	- For on-prem AD, use on-prem Active Directory or PowerShell to obtain a list privileged users in a domain. 
	- For Azure AD, use Azure AD Privileged Identity Management (PIM) or the PowerShell API.

###### Adopt a privileged access strategy

- Azure AD customers should follow the rapid modernization plan (RAMP) to quickly adopt Microsoft's privileged access strategy if they aren't already.

##### Audit Relationships with Cloud Service Providers (CSPs)

- In cloud environments, ensure permissions auditing includes shared trusts or identity relationships with third-party CSPs in which the identity is a resident on the CSP's tenant but is also capable of performing actions in the organization's M365 environment.
    - Prioritize accounts associated with the threat actor
    - Prioritize accounts that were associated with the compromised administrators, services, and users known to be leveraged by the adversary. 
    - Ensure SIEMs are configured to receive Windows event logs and exploit these logs to analyze events associated with the use or creation of privileged actions. 

##### Ensure Highly Privileged Accounts are Delegated Just Enough Administration (JEA)

Considerations should exceed to what is immediately associated with the incident: 

- Focus recovery and response efforts on accounts belonging to highly privileged groups or recently obtained, undocumented privileges. These accounts usually have full administrative rights, such as Domain admins, Enterprise admins, and Schema admins, and are members of the forest root domain. 
- Explore all other accounts with limited, but still significant, rights (Account Operators, Server Operators, DNSAdmins) are also an important priority. 
- For built-in groups and custom groups, PowerShell can be used to enumerate their membership. When a highly privileged account is identified, consider granting the minimal rights and accounts needed to function, following the principles of JEA.

##### Review Access Control Lists to Identify Potential Backdoor Access

When auditing privileges, review access control entries to ensure they are delegated according to the Principle of Least Privilege (PoLP) to limit the risk of backdoor access to additional powers. See the following guidance for recommendations when auditing AD access control listings.

- Consult as a team to determine if an account's permissions should be revoked.
- Determine whether each identified account of concern should maintain their current privileges. 
- When conducting the assessment, abide by the principle of least privilege. 
- Revoke all accounts that are unnecessary or possess privileges not expressly required by an account's function.
- Accounts identified as having passwords past a certain age should be rotated.

##### Respond to Excessive Privileges

- If accounts with excessive privileges are identified, revoke privileges assigned to the user or group.  If the account is unmanaged, decommission the account.  
- Document any changes to privileges.  

##### Investigate the utility of 3rd-Party solutions

Organizations conducting account privilege auditing should consider the applicability of third-party and opensource tools to streamline the audit process, particularly for highly complex environments. While every tool may not be appropriate for every organization, teams should explore what tools are available and whether they can be used for their environments. Some possibilities include:

- AD ACL Scanner - PowerShell tool used to create reports of access control lists and system access control lists in Active Directory. Useful for rapidly comparing Access Control Lists using update sequence number (USN) from replication metadata. 
- BloodHound - Uses graph theory to identify relationships within an within an Active Directory or Azure environment, allowing defenders to understand privilege relationships in their environment to revoke where appropriate. 
- Lithnet Access Manger - opensource software designed to allow the delegation of sensitive administrative access to computers for on-prem environments.

In addition, many commercial tools can also be used to perform privilege access management auditing and can be used to generate reports. 

After completion of a privilege audit, organizations should plan to regularly review and update privileges on an ongoing basis. More comprehensive assessments of account privileges should be scheduled in a timeline informed by the time and budgetary constraints of the organization.

#### References

- User Account Control settings and configuration | <https://learn.microsoft.com/en-us/windows/security/identity-protection/user-account-control/user-account-control-security-policy-settings>
- least privilege | <https://csrc.nist.gov/glossary/term/least_privilege>
- Privileged access: Strategy | <https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-strategy>
- Just Enough Administration | <https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/jea/overview?view=powershell-7.4>
- "Admin Free" Active Directory and Windows, Part 1- Understanding Privileged Groups in AD | <https://learn.microsoft.com/en-us/archive/blogs/lrobins/admin-free-active-directory-and-windows-part-1-understanding-privileged-groups-in-ad>

### CM0060 : Restrict and Monitor Domain Accounts with Local Administrator Access to Workstations

#### Details

* **ID:** CM0060
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable, Examine
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; local administrator rights and domain accounts

#### Intended Outcome

Restricting and monitoring domain accounts with local administrator access to standard workstations prevents privilege escalation and impedes attempts at credential access and lateral movement.

#### Introduction

When a domain account signs into a standard workstation, those account credentials may be cached. If an adversary compromises a standard workstation, they will be able to retrieve cached credentials belonging to other domain accounts. With these credentials, the adversary will be able to move vertically or horizontally in the network in pursuit of their ultimate objective(s). If the credentials obtained by the adversary belong to a domain account with local administrator access, the adversary will be able to leverage these privileges to persist in the network.

#### Preparation

- Consult operations, documentation and personnel regarding needed actions to be performed as a local admin and device permissions.

#### Risks

No Risks content identified.

#### Guidance

##### Monitor

Monitoring activities for domain accounts with local privilege access will involve logging commands and tracking network activity. If an adversary has compromised a domain account with local privileged access to a workstation, their next goal will be to discover more information that will aid in pivoting. They may attempt to steal the SAM and System hive for offline cracking or use mimikatz to dump credentials stored on the host. Monitoring should track for use of the "reg save" command or vssadmin to stage the SAM and SYSTEM file in a folder for exfiltration. Windows Security Event ID 4656 can be used to track calls to the lsass.exe process. 

Attempts could also be made to use other local accounts to connect to a different workstation using PsExec or pass-the-hash tactics. PsExec logs can be tracked by Windows security log 5145 and Windows system log 7045. SMB connections to remote systems could be another indicator of attack. 

##### Restrict

Granting domain accounts local privileged access could be permissible in instances where the host is blocked or has restricted access to the internal network. Additionally, no credentials stored or open connections to the host from internal devices should be allowed or else that could enable the adversary to pivot to other hosts with stolen credentials.

#### References

- GPO Abuse Privilege Escalation to Local Admin | <https://medium.com/@ericwsound/gpo-abuse-privilege-escalation-to-local-admin-cb212a1b4fdc>
- Implementing Least Privilege Administrative Models | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/implementing-least-privilege-administrative-models>
- Appendix H: Securing Local Administrator Accounts and Groups | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/appendix-h--securing-local-administrator-accounts-and-groups>
- Mimikatz detection using Windows Security Event Logs | <https://www.linkedin.com/pulse/mimikatz-detection-using-windows-security-event-logs-samir-b->
- Threat Hunting: How to Detect PsExec | <https://www.praetorian.com/blog/threat-hunting-how-to-detect-psexec/>
- Detecting PsExec lateral movements: 4 artifacts to sniff out intruders | <https://www.hackthebox.com/blog/how-to-detect-psexec-and-lateral-movements>

### CM0063 : Investigate Suspicious Login Attempts

#### Details

* **ID:** CM0063
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Examine
* **Status:** Active
* **Nice Work Role:** Incident Response (PD-WRL-003)
* **Skills & Knowledge:** Incident response; authentication logs and suspicious login analysis

#### Intended Outcome

Investigating suspicious login attempts detects adversary credential access and lateral movement.

#### Introduction

Cyber responders should follow best practices regarding monitoring systems for potential breaches. Two areas for consideration are external logins and internal logins. Adversaries may continue to use credential access techniques and/or abuse valid accounts after eradication and recovery efforts. 

##### External Login Attempts

External attacks for credential access will be for initial access to the environment. Investigate web application authentication logs, associated IP addresses, and frequency of http requests. An additional area of investigation is remote logins. Network activity should be monitored for signs of brute force, failed login attempts, and origin source. 

##### Internal Login Attempts

Internal login attempts may occur when an account in the environment has been compromised and the adversary is looking to move laterally or escalate privileges. Internal logins are suspicious if a logged in user or device is attempting to access accounts or devices not within the scope of their duties or usual activities.

#### Preparation

No Preparation content identified.

#### Risks

No Risks content identified.

#### Guidance

To investigate suspicious login attempts, consider these 4 "W"s: 

- Who: The user(s) attempting to gain access,
- When: At what times were access attempts occurring and frequency of attempts,
- Where: The associated IP/MAC address the requests are coming from, and
- What: The platform to be accessed (host, network service, web application, etc). 

After applying these 4 "W"s, it may be necessary to lock the account and send a notification to the affected user(s) to reset their secrets. 

##### Incident Counter Strategies

To counter suspicious login attempts, it may be necessary to move an account to a protected users security group or an equivalent. Doing so will help protect against credential theft for both devices and users.
Another strategy will be to tune EDR, SIEMs, threat hunting tools, etc., to an ongoing threat actors potential targets. This will be useful in restricting an adversary's actions, determining their goals, and removing them from all affected systems. 

###### Windows Event Logs

Responders should review event logs in case of an incident to check for suspicious activity. These logs can be found in C:\Windows\System32\winevt\Logs\ or in event viewer's Window's Security logs and filtering for event IDs 
* Event ID: 4624 Captures successful logon events and will be an important log to monitor. This log also captures "Logontypes" with types 3, 9, and 10 being most important for suspicious activity. 
    - Logon type 3 refers to users logging in through network shares such as SMB. Adversaries will often use pass-the-hash or a discovered password to get an interactive shell or discover more information using a user's credentials. 
    - Logontype 9 can be suspicious if a regular user uses the "runas" command to perform actions as another user on the network. 
    - Logontype 10 captures remote log-in such as WinRM and RDP which is often used by adversaries that have stolen credentials. 
 * Event ID: 4625 Captures failed logon events and will an another important event to monitor. It will be important to pay attention to the status codes which are in hexadecimal format.
     - 0xC000006F describes a user that attempts to log-in outside of work hours. If the machine is configured to reject logon attempts outside of duty hours, this could be an indicator of attack (IoA).
     - 0xc000015b describes a user that attempts to log-in to a machine not associated with their account. This could be a sign of pivoting attempts by an adversary and should be monitored. 
* Event ID: 4648 Captures logons using explicit credentials such as with the "runas" command. 

\> **Enable Auditing**



To enable auditing of logon events on a host follow these steps: Open gpmc.msc -> Computer Configuration -> Windows Settings -> Security Settings -> Local Policies -> Audit Policy -> Audit Account Logon Events -> Checkmark Success and Failure. 
The steps are the same for Active directory except for these additional steps: Open gpmc.msc on domain controller -> Select Domain -> right-click domain and click "Create a GPO in this domain, and Link it here" -> Enter a GPO name -> Right click on new GPO and select edit. Then follow the rest of the steps from enabling on a host. 

##### Post-Incident Activities

After an incident occurs, compromised accounts should be monitored to verify no backdoor access mechanisms remains. This would include verifying vulnerabilities that were patched have not created another vulnerability that allows access to the same or different accounts.

#### References

- How to investigate user logins | <https://www.cybertriage.com/blog/training/how-to-investigate-user-logins-intro-to-incident-response-triage-2021/>
- Audit logon events | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/basic-audit-logon-events>
- Windows Security Log Event ID 4624 | <https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4624>
- Windows Security Log Event ID 4625 | <https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4625>
- 4624 (S): An account was successfully logged on | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4624>
- How to See Who Logged Into a Computer | <https://www.howtogeek.com/124313/how-to-see-who-logged-into-a-computer-and-when/>
- Check User Login History in Windows Active Directory | <https://www.lepide.com/how-to/audit-who-logged-into-a-computer-and-when.html>
- Audit logon Events | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/basic-audit-logon-events>
- How to Detect Pass-The-Hash Attacks | <https://blog.netwrix.com/2021/11/30/how-to-detect-pass-the-hash-attacks/>

### CM0080 : Block and Reissue Tokens

#### Details

* **ID:** CM0080
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable, Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Identity administration; token revocation and reissuance

#### Intended Outcome

Blocking and reissuing tokens blocks adversary persistence and lateral movement using tokens.

#### Introduction

A token is an authorization file that is generated by a server and
stored client-side. Tokens are often used for authentication,
authorization, and for storing user preferences or session information.
Tokens can either be "stateful" -- stored in a server-side database and
sent to the client to be stored in a browser cookie (e.g., session IDs)
-- or more commonly "stateless" and only stored in client-side data
structures (e.g., JSON Web Tokens and opaque bearer tokens such as
access tokens.)

Adversaries can steal tokens used for stateful authentication by
compromising a server and accessing session information stored in the
server's database. However, because HTTP is inherently stateless,
adversaries most often steal stateless tokens by compromising the client
machine and performing "pass-the-cookie" attacks. For this reason,
stateless tokens should be securely kept in cookies with the HttpOnly
attribute to mitigate theft.

An adversary that steals a token will be able to circumvent multi-factor
authentication (MFA) to hijack a user account and impersonate a user,
issuing fraudulent authenticated API calls. In doing so, an adversary
may be able to access resources in cloud and container-based
applications and software-as-a-service (SaaS).

#### Preparation

- Verify suspicious activity of the potentially compromised user account by reviewing user and machine logs.
- Utilize Microsoft's investigation checklist for suspicious activities and Microsoft Entra ID Protection (formerly Azure Active Directory) alerts.

#### Risks

- Reissuing tokens may disrupt legitimate sessions.

#### Guidance

If an organization suspects that a token associated with a hijacked
account was stolen, they should immediately do the following.

1.  **Revoke compromised tokens or update revocation list**. If the
    compromised account uses stateful authentication, any database
    records containing session information of the compromised user
    account should immediately be invalidated.

If access was granted using a stateless token (e.g., JWTs) they will not
be stored in any server-side database and therefore cannot be
invalidated. However, the refresh token used to sign the access token
may be invalidated if stored server-side by using a revocation list (aka
token deny list) on the server. Refresh tokens stored server-side may
also be rotated, invalidating old refresh tokens and issuing new ones.
Performing both actions to refresh tokens may temporarily disrupt the
adversary when they request a new signed access token.

2.  **Force a password reset and consider disabling compromised
    account:** By resetting an account's password and requiring the user
    set a new password, an adversary that has hijacked the session and
    modified the user's login credentials for access will be unable to
    use their credentials for access. This is a temporary solution, as
    an adversary who still has the ability to steal JWT may be able to
    perform credential modification again. Implementing multi-factor
    authentication may further slow the adversary. Disabling the account
    will inhibit the ability of the adversary to perform actions with
    the compromised user account.

3.  **Identify the expiration timeline of the token and shorten the
    duration of subsequent tokens**. Short-lived tokens are advisable
    over long-term tokens. If a short-lived token is compromised, the
    time-window that an attacker will be able to use the stolen token
    will be narrowed. Incident response teams should review the life of
    tokens and reduce the duration of subsequent tokens if deemed
    necessary. Reducing the duration of stateless tokens to a shorter
    length of time (e.g., 5 minutes) may slow the adversary, as they
    will need to re-steal subsequent tokens. However, if an adversary
    manages to steal one, chances are they will be able to perform the
    theft again.

4.  **Trace source of attack:** An adversary that can steal tokens has
    either compromised a client or server environment. As part of
    incident response, teams will need to identify the source of
    compromise, and whether the compromised account was part of a larger
    supply-chain compromise if authentication is provided by a provider.

5.  **Remove malicious changes introduced or used by the adversary.** An
    adversary that gains access to a user account via token theft may
    have added malicious email rules or misconfigured MFA with new
    devices. To respond to these actions, see CM0082: Audit/Remove
    Suspicious Email Forwarding Rules and CM0071: Unenroll Suspicious 
    Multifactor Authentication (MFA) Device from Microsoft User Account.

#### References

- What Happens If Your JWT Is Stolen? | <https://developer.okta.com/blog/2018/06/20/what-happens-if-your-jwt-is-stolen>
- Token tactics: How to prevent, detect, and respond to cloud token theft | <https://www.microsoft.com/en-us/security/blog/2022/11/16/token-tactics-how-to-prevent-detect-and-respond-to-cloud-token-theft/>
- Revoke user access in Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access>
- Token Theft Playbook | <https://learn.microsoft.com/en-us/security/operations/token-theft-playbook>
- Token-based Authentication: Everything You Need to Know | <https://www.strongdm.com/blog/token-based-authentication>
- Token Types | <https://cloud.google.com/docs/authentication/token-types>

### CM0084 : Restrict Accounts with Privileged Active Directory \(AD\) Access from Logging into Endpoints

#### Details

* **ID:** CM0084
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; privileged accounts and endpoint logon rights

#### Intended Outcome

Restricting accounts with privileged Active Directory (AD) access from logging into endpoints blocks adversary lateral movement via privileged AD access.

#### Introduction

Accounts with domain privileges should only be accessed through designated Privileged Access Workstations (PAWs). If an adversary compromises a privileged or service account, they may attempt to perform lateral movement by accessing workstations, common access servers, and other endpoints. To disrupt the ability of an adversary to access these endpoints, system administrators should block accounts with privileged AD access, such as Domain Admins, from being able to log into unauthorized endpoints.

#### Preparation

- Assess the impact of the mitigation on the job activities of the affected accounts. 
- If containing the adversary, inhibiting their access to the compromised account first by first rotating credentials.   
- Verify whether the user right is absolutely required by a service account. If so, create a Group Managed Service Account (gMSA) and delegate only the necessary privileges for the service running the task(s).

#### Risks

- Removing the ability for a service account to log into an endpoint may disrupt services or processes on the endpoint.

#### Guidance

##### Apply Deny Log On User Rights

To deny accounts with privileged AD access from logging into endpoints, the following restrictions should be enforced on the account(s):

- Deny access to this computer from the network (SeDenyNetworkLogonRight)
- Deny logon as a service (SeDenyServiceLogonRight)
- Deny log on as a batch job (SeDenyBatchLogonRight)
- Deny log on locally (SeDenyInteractiveLogonRight)
- Deny log on through Remote Desktop (sometimes known as Deny log on through Terminal Services) (SeDenyRemoteInteractiveLogonRight)

These user right restrictions may be assigned to a new or existing Group Policy Object (GPO) using the Group Policy Editor (GPE) (gpedit.msc)

Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment 

When assigning the "deny access to this computer from the network", include the security identifier (SID) flag S-1-5-114.

Afterwards, link the GPO to the appropriate domain, site, or organizational unit (OU).

In addition to the above method, an administrator may use PowerShell to configure user rights. 

##### Remove Unauthorized Log On User Rights

After applying the 'deny' user rights to an account or group, system administrators should remove the equivalent 'log on' user rights. These include

- Access this computer from the network (SeNetworkLogonRight)
- Logon as a service (SeServiceLogonRight)
- Log on as a batch job (SeBatchLogonRight)
- Allow log on locally (SeInteractiveLogonRight)
- Allow log on through Remote Desktop Services (SeRemoteInteractiveLogonRight)

While the "deny" rights override the "log on" rights, accounts should be configured to possess either one or the other - not both. 

Force Group Policies updates with `Gpupdate /force` to ensure the policy changes are applied.

#### References

- Proactive Preparation and Hardening to Protect Against Destructive Attacks | <https://cloud.google.com/blog/topics/threat-intelligence/protect-against-destructive-attacks/>
- Implementing Least-Privilege Administrative Models | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/implementing-least-privilege-administrative-models>

### CM0092 : Reset Entra Seamless Sign\-on Account Password

#### Details

* **ID:** CM0092
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Microsoft Entra ID administration; Seamless SSO accounts and password rotation

#### Intended Outcome

Resetting the Microsoft Entra seamless sign-on account password terminates persistence and privilege escalation via hijacking of the seamless sign-on account.

#### Introduction

Microsoft Entra seamless single sign-on (formerly Azure Active Directory (AD) Seamless Single Sign-On or Azure AD / AAD Seamless SSO) is a Microsoft Entra ID feature that automatically signs users in when they are on a on-premises domain joined device.

When Entra seamless SSO is first configured for an organization, a service principal named AzureADSSOACC is created in the on-premises AD and in each AD forest that synchronizes to Entra ID via Entra Connect. By default this account's password is not set to expire despite being particularly sensitive and should therefore be refreshed every 30 days.

#### Preparation

- Confirm that the organization has implemented Entra seamless SSO. Organizations may not be using Entra seamless SSO and instead use Windows Hello for Business or simply just Entra (formerly Azure AD) Hybrid Join.
- Ensure the system administrator rolling over the Kerberos decryption key possesses domain and global admin/hybrid identity administrator credentials.

#### Risks

- Removing the domain administrator account from the Protected Users group may place the domain administrator at greater risk of compromise. If using the Protected Users group for domain administrators, return the account back to the Protected Users group after rotating the Entra Seamless SSO Password.

#### Guidance

##### Reset Entra Seamless SSO Password with Azure AD PowerShell

System administrators should follow Microsoft's documentation and use Azure AD PowerShell to reset the Entra seamless SSO password. The following are instructions for Azure AD PowerShell. Note that Microsoft is expected to depreciate Azure AD PowerShell and replace it with Microsoft Graph PowerShell in March 2024. 

1. Sign into the Entra Connect server with domain administrator account (note that if the domain administrator is a member of the Protected Users group, this operation will fail.)
2. Import the PowerShell module `AzureADSSO.psd1`
3. Run PowerShell as administrator and call `New-AzureADSSOAuthenticationContext` to sign in with Global administrator or Hybrid administrator credentials
4. Call `Get-AzureADSSOStatus | ConvertFrom-Json` to retrieve a list of AD forests where AD seamless SSO is enabled.
5. Call `Update-AzureADSSOForest`.
6. Call `$Cred = Get-Credential` 
7. Call `Update-AzureADSSOForest -OnPremCredentials $creds` to update the Kerberos decryption key for AZUREADSSO in an AD forest and Entra ID. 
8. Verify the password for AzureADSSOACC has been rotated.
9. Repeat this process for each AD forest with AD seamless SSO. Ensure these forests have connectivity to the global catalog server (TCP 3268 and TCP 3269). This does not need to be done on Entra Connect servers in staging mode. `Update-AzureADSSOForest` should not be run more than once per forest.

#### References

- Microsoft Entra seamless single sign-on | <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso>
- Microsoft Entra seamless single sign-on: Frequently asked questions | <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-faq#how-can-i-disable-seamless-sso->
- Az - Seamless SSO | <https://cloud.hacktricks.xyz/pentesting-cloud/azure-security/az-lateral-movement-cloud-on-prem/azure-ad-connect-hybrid-identity/seamless-sso>
- Remediation and Hardening Strategies for Microsoft 365 to Defend Against UNC2452 | <https://www.mandiant.com/sites/default/files/2021-10/Mandiant-unc2452-remediations-and-hardening-strategies-whitepaper.pdf>

### CM0104 : Enable Interactive Logon and Require Smart Card Policy for Privileged User Accounts

#### Details

* **ID:** CM0104
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; smart card authentication and privileged logon policies

#### Intended Outcome

Enabling Interactive logon and requiring smart card policy for privileged user accounts prevents adversaries from logging into privileged accounts via cracked credentials.

#### Introduction

Adversaries frequently take advantage of stolen credentials to abuse privileged accounts. Smart cards can add a physical layer of security and two-factor authentication for cards that require personal identification numbers (PINS).

#### Preparation

A smart card solution for organization is required including a public key infrastructure, smart cards, and smart card readers. Building and implementing a new smart card solution during remediation for this countermeasure is not recommended.

Determine if the time and resources for the preparation of the this countermeasure are an efficient approach.

Distribution of smart cards and smart card readers to those who need to access the privileged accounts.

#### Risks

This countermeasure could result in loss of access to privileged user accounts by Administrators if incorrectly configured.

#### Guidance

##### Enable Interactive logon: Require smart card via group policy

The setting "Interactive logon: require smart card" (or "Interactive logon: Require Windows Hello for Business or smart card" for windows 10 or newer) refers to a Group policy option that requires users to sign in via a smart card or Windows Hello for Business Method. By default, the policy value that controls this is located in 'Computer Configuration>Windows Settings>Security Settings> Local Policies>Security Options'. Enable this policy for the Domain Admins security group to require privileged users specifically. It is recommended that implementation should be gradually tested and monitored to ensure it is configured correctly and effectively.

##### Enabling manually

Individual accounts can also have smart cards required for login via the account's properties tab in Active Directory Users and computer tool. The flag to set can be found account tab in the "Account options" section.

#### References

-   Interactive logon: Require Windows Hello for Business or smart card | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/interactive-logon-require-smart-card>
-   Appendix D: Securing Built-in Administrator Accounts in Active Directory | <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/interactive-logon-require-smart-card>
-   KnowledgeBase: Windows Hello for Business satisfies Smartcard is required for interactive logon requirements | <https://dirteam.com/sander/2021/12/03/knowledgebase-windows-hello-for-business-satisfies-smartcard-is-required-for-interactive-logon-requirements/>

### CM0112 : Remove Extraneous and Stale Accounts

#### Details

* **ID:** CM0112
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Eliminate
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Identity administration; account lifecycle management and stale account removal

#### Intended Outcome

Removing extraneous and stale accounts blocks or restricts adversary initial access, persistence, defense evasion, and lateral movement using said accounts.

#### Introduction

Extraneous or stale accounts are accounts that are considered no longer active in an environment and may be unmonitored or have expired credentials, making them targets for attackers. They can also be used by former employees whose accounts are still active, posing additional security risks.

#### Preparation

- Identify organization's standard procedures regarding inactive user accounts and how long after last logon or password reset an account is considered "inactive".
- Identify de-provisioning procedures for user accounts.

#### Risks

No Risks content identified.

#### Guidance

This countermeasure addresses only extraneous user accounts for employees and other contractors; auditing and removing service accounts for legacy applications may require more nuance than is presented here. 

- Audit all Active Directory (AD) users where the password age is over the company's policy for inactivity. The following PowerShell command locates all users where password hasn't changed for 180 days (6 months): `Get-ADUser -Filter '(PasswordLastSet -lt $d) -or (LastLogonTimestamp -lt $d)' -Properties PasswordLastSet,LastLogonTimestamp | ft Name,PasswordLastSet,@{N="LastLogonTimestamp";E={[datetime]::FromFileTime($_.LastLogonTimestamp)}}`, where `$d = [DateTime]::Today.AddDays(-180)`.
- Disable all found accounts and move them to a separate organizational unit (OU).
- After de-provisioning, certain circumstances may warrant deleting the inactive account. While deleting accounts reduces the attack surface, it may lead to complications with services linked to the AD or cause issues should the account be needed again in the future. Defer to the organization's standard account de-provisioning procedures.

#### References

- Regularly check for and remove inactive user accounts in the Active Directory | <https://learn.microsoft.com/en-us/services-hub/unified/health/remediation-steps-ad/regularly-check-for-and-remove-inactive-user-accounts-in-active-directory>

### CM0114 : Enable Microsoft Conditional Access Policy Templates

#### Details

* **ID:** CM0114
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Microsoft Entra ID administration; Conditional Access templates and access controls

#### Intended Outcome

Enabling Microsoft Conditional Access Policy templates blocks or restricts an adversary from lateral movement and privilege escalation using legitimate credentials.

#### Introduction

Microsoft Conditional Access is a zero-trust security parameter to help manage user and device identity, taking signals from multiple sources; if users want to access resources, they have to perform some action (the condition). Administrators can use conditional access policies to implement access controls for their organization.

Commonly applied policies include requiring multifactor authentication (MFA) for users with administrator roles and privileges, requiring MFA for Microsoft Azure management, blocking users and accounts using legacy authentication protocols, and blocking access attempts from specific geographic locations. Multiple policies may apply to a single user, and in that case both policies must be fulfilled before access is granted. Conditional access makes it harder for adversaries to use legitimate credentials to access a network remotely, since policies may require MFA or a trusted device before granting access.

#### Preparation

- Add and configure appropriate licenses. Conditional Access Policies require the Microsoft Entra ID P1 or Microsoft 365 Business Premium license. Any risk-based policies require an Entra ID P2 license and access to Microsoft Entra ID Protection.  
- Identify appropriate access policies for users, devices, services, and roles.
- Identify which templates or policies within the templates fit organizational and business needs.

#### Risks

Changing access control policies and methods can be disruptive to operations, as users may lose access to their accounts or need to set up additional authentication methods.

#### Guidance

To minimize disruption caused by changing access control, consider rolling out policies in phases so help desk support is not overwhelmed and alerting users of changes.

Microsoft provides templates in the following categories:
- Secure Foundation
- Zero Trust
- Remote Work
- Protect Administrator
- Emerging Threats

Some policies may require additional licenses. 

Navigate to the templates in the Microsoft Entra admin center under `Protection > Conditional Access > Create new policy from templates`.
- Select the appropriate policies and templates. 
- Add users and groups the policies will apply to. The creators of the policies will be excluded; to exclude other users, modify the policy after creation. Delete the account used to create the policy if exclusions are not required.  

##### Develop New Policies for Future Incidents (Optional)

Microsoft allows policy creation without using templates. Configure conditional access policies aligning with organizational business needs to aid in future incident response. 
- In Microsoft Entra admin center, navigate to `Protection > Conditional Access`.
- Select `Create new policy`, and enter the name for the policy.
- Set Assignments to `Users or workload identities` and ensure that under `What does this policy apply to?` and `Include`, `Users and groups` is selected.
- Add users or groups to the policy.
- Configure conditions for the policy. 

For more detailed walkthrough steps, see "Tutorial: Secure user sign-in events with Microsoft Entra multifactor authentication" in the **References** section.

#### References

- What is Conditional Access? | <https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview>
- Conditional Access policy templates | <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policy-common?tabs=secure-foundation>
- Configuring Azure Active Directory Conditional Access | <https://learn.microsoft.com/en-us/appcenter/general/configuring-aad-conditional-access>
- Tutorial: Secure user sign-in events with Microsoft Entra multifactor authentication | <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-azure-mfa?bc=%2Fazure%2Factive-directory%2Fconditional-access%2Fbreadcrumb%2Ftoc.json&toc=%2Fazure%2Factive-directory%2Fconditional-access%2Ftoc.json#create-a-conditional-access-policy>

### CM0118 : Revoke Existing Administrator Permissions and Deploy New Administrator Accounts

#### Details

* **ID:** CM0118
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Identity administration; privileged account replacement and permission revocation, Microsoft Entra

#### Intended Outcome

Revoking existing administrator accounts and permissions and deploying new ones blocks an adversary from persistence, lateral movement, and privilege escalation using existing administrator credentials.

#### Introduction

Administrator and other privileged accounts are high priority targets for adversaries for lateral movement and privilege escalation. To evict adversaries out of an environment where they hold privileged access, all privileged accounts need completely new credentials, tokens, and access control.

#### Preparation

- Identify all administrator and privileged accounts in the environment.
- Determine what time interval for changing credentials would cause the least disruption to business operations. 
- Locate the administrator account provisioning policy, if one exists for the organization.

#### Risks

- Mass credential resets are disruptive to business operations. Administrators will lose access to their accounts and files for some time before new accounts are set up and configured. Consider deprovisioning and re-provisioning accounts during times during slower times of the workday.
- Improper configuration or provisioning of accounts may cause all administrators to be locked out of the system and unable to revert changes. Peer review all configurations before rolling out changes.

#### Guidance

Credential revocation and assignment can be done through Group Policy Objects (GPOs) for all users or machines in organizational units, or permissions can be revoked manually on each machine. In Active Directory (AD) environments, managing permissions through GPOs is recommended. 

##### Revoke existing permissions

Locate the administrator account deprovisioning policy. If one does not exist, create a new GPO policy, then edit it:
- In the policy, navigate to `Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups`.
- Add a new rule for the local group.
- Select the `Update` option in the Action field.
- Select the privilege level from the Group Name dropdown.
- Add all administrators to the group.
- Select the `Remove from this group` action. 
- Link the new policy with the Computer organizational unit (OU).
- If the account was only used for privileged access and can safely be removed from the environment once disabled, delete the account.  
- Force the GPO update using the `gpupdate /force` command. 

##### Create and deploy new accounts

To fully remove an adversary's foothold in a network, it may be necessary to create new accounts for all users whose administrative privileges got revoked in the previous step, so that their accounts are no longer under adversary control but they have all the roles necessary to do their jobs. To create new users, the User Administrator role is required.
- In Microsoft Entra admin center, navigate to `Identity > Users > All users`.
- Select `New user > Create new user`.
- Create the new user by filling out appropriate remaining fields. Repeat as necessary.
- Assign necessary roles to the user.

#### References

- Effective strategies for conducting Mass Password Resets during cybersecurity incidents | <https://techcommunity.microsoft.com/t5/microsoft-security-experts-blog/effective-strategies-for-conducting-mass-password-resets-during/ba-p/4159408>
- How to create, invite, and delete users | <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users>
- Adding Domain Users to the Local Administrators Group in Windows | <https://woshub.com/add-domain-users-local-admin-group-gpo/>

### CM0122 : Restrict SYSVOL Credential Theft

#### Details

* **ID:** CM0122
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; SYSVOL permissions and Group Policy credential protection

#### Intended Outcome

Restricting access to credentials stored in SYSVOL folders prevents adversaries from stealing or misusing sensitive data embedded in Group Policy Preferences (GPP) thereby limiting their ability to escalate privileges, maintain persistence, and/or perform lateral movement using the acquired credentials.

#### Introduction

Active directory environments are a prime target for organized threat groups, as compromising SYSVOL can grant attackers access to sensitive credentials and configurations. The SYSVOL shared folder contains important components such as Group Policy Objects (GPOs), Group Policy Preference (GPP) files, and logon/logoff scripts, which are critical for domain authentication.

#### Preparation

* **Backup SYSVOL:** Ensure a reliable backup of SYSVOL exists before making any changes to prevent unintended disruptions.

#### Risks

- Incorrect modification of SYSVOL contents or permissions can lead to disruptions in Group Policy Object (GPO) functionality.
- Failure to audit and remove unsecured credentials can lead to the compromise of privileged accounts.
- Altering SYSVOL or Netlogon folder permissions without proper preparation can lead to disruptions in domain controller services.

#### Guidance

##### Restrict Credential Exposure in SYSVOL

1. **Identify and Remove Embedded Credentials:**
    
    - Search for `.XML` files in SYSVOL that may contain embedded credentials used in Group Policy Preferences (GPPs).
    - Delete any credentials found in these files, particularly those that use `cpassword` attributes, which store password data in an insecure format.
    - Ensure that administrative accounts and sensitive services do not rely on embedded credentials in GPPs.
2. **Secure SYSVOL Access Permissions:**
    
    - Audit access control lists (ACLs) on SYSVOL and Netlogon shared folders.
    - Restrict access to SYSVOL to only necessary accounts and services, such as domain admins and system services.
    - Review and minimize the number of users with the ability to edit GPOs that affect SYSVOL content.
3. **Utilize Protected Users Security Group:**
    
    - Add privileged accounts to the **Protected Users** security group to prevent these accounts from being cached in memory or stored in SYSVOL with embedded credentials.
    - This group prevents members from using legacy authentication mechanisms, reducing exposure to attacks on SYSVOL or GPP-stored credentials.
4. **Monitor and Audit SYSVOL Changes:**
    
    - Enable logging of changes to SYSVOL directories and monitor for unauthorized modifications.
    - Regularly audit SYSVOL for new GPPs or other policies that might store credentials or introduce other vulnerabilities. Pay particular attention to GPP .xml files.
5. **Implement Privileged Access Management (PAM):**
    
    - Use a Privileged Access Management (PAM) solution to better control access to privileged accounts and sensitive data within SYSVOL.
    - Ensure all privileged access is granted for limited timeframes and with proper monitoring, reducing the chance of credentials being misused.

##### Audit SYSVOL Content

* **Continuous Auditing:** Establish a regular cadence for auditing SYSVOL content, focusing on GPP files and any potentially exposed credentials.
* **Remove Obsolete Files:** Delete any unused or obsolete files and GPOs within SYSVOL that could serve as attack vectors.

#### References

- How to Rebuild the SYSVOL Tree and its Content in a Domain | <https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/rebuild-sysvol-tree-and-content-in-a-domain>

- Securing SYSVOL: Threats, Protection, and Recovery | <https://www.cayosoft.com/sysvol/>

- Privilege Escalation via Group Policy Preferences (GPP) | <https://www.mindpointgroup.com/blog/privilege-escalation-via-group-policy-preferences-gpp>

### CM0124 : Disable On\-Premise Active Directory \(AD\) Accounts with Privileged Roles in Entra ID

#### Details

* **ID:** CM0124
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory/Entra ID administration; hybrid identities and privileged account restrictions

#### Intended Outcome

Disabling privileged on-premises Active Directory (AD) accounts in Entra ID prevents an adversary's attempts to achieve persistence or privilege escalation by abusing administrator or domain accounts.

#### Introduction

An on-premises domain is managed by the organization, as opposed to a managed domain via Microsoft Entra Domain Services, which is managed by Microsoft. On-premises domains are often integrated with Entra ID for reliability, security, and cost optimization. Due to integration, users on-premises use their same credentials to authenticate with Entra ID and the managed domain. 

Adversaries may use compromised on-premises administrator accounts to authenticate with Entra ID and exploit resources available in the managed domain.

#### Preparation

- Identify all on-premises AD accounts with privileged roles in Entra ID to be disabled.
- Identify organization's standard account de-provisioning procedure for administrator and other privileged accounts. 
- Identify any emergency access accounts.

#### Risks

- Administrators in the on-premises domain will not be able to access their accounts. In the case that all administrators are locked out, consider using emergency access accounts to restore access. The default *support* and *cyberx* accounts may be used.
- Accounts removed from on-premises domains do not automatically get removed from Entra ID. If an account needs to be removed from both locations, remove it from Entra ID as well.

#### Guidance

Users can be removed or disabled manually through PowerShell or removed from the administrator groups using Group Policy Objects (GPOs). This section provides guidance on disabling administrator accounts in both an on-premises domain and in Entra ID. 

To find all users with an administrator (or other privileged) role, navigate to `Identity > Roles & admins > Roles & admins` in the Microsoft Entra admin center and select the desired role. The `Assignments` page will list all the users with that role. 

##### Manually disable on-premises users

These commands require administrator permissions. 

- Run `Disable-ADAccount -Identity <account_to_disable>`.
- Reset that user's password twice in the AD. 

##### Manually disable Entra ID users

Entra ID provides steps both to remove roles from a user account to revoke their administrator privileges, or to delete the account entirely. Defer to the organization's account de-provisioning procedures. 

- To remove an administrator role:
	- Open Microsoft Entra admin center, navigate to `Identity > Users > All users`.
	- Select the user to remove the role from and select `Assigned Roles`.
	- Select the role to remove and click `Remove assignment`.
	
- To delete a user account:
	- Open Microsoft Entra admin center, navigate to `Identity > Users > All users`.
	- Select the user to delete, select `Delete`. 

##### Remove users from privileged accounts using Group Policy

Locate the administrator account deprovisioning policy. If one does not exist, create a new GPO policy, then edit it:
- In the policy, navigate to `Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups`.
- Add a new rule for the local group.
- Select the `Update` option in the Action field.
- Select the privilege level from the Group Name dropdown.
- Add all administrators to the group.
- Select the `Remove from this group` action. 
- Link the new policy with the Computer organizational unit (OU).
- If the account was only used for privileged access and can safely be removed from the environment once disabled, delete the account.  
- Force the GPO update using the `gpupdate /force` command.

#### References

- Manage emergency access accounts in Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access>
- What is Microsoft Entra Domain Services? | <https://learn.microsoft.com/en-us/entra/identity/domain-services/overview>
- Revoke user access in Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access#revoke-access-for-a-user-in-the-hybrid-environment>
- Add and manage admin accounts | <https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-manage-admin-accounts>

### CM0125 : Reset and Monitor adminCount Attribute

#### Details

* **ID:** CM0125
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh, Examine
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; adminCount attributes and protected account permissions, Powershell

#### Intended Outcome

Resetting and monitoring the adminCount attribute blocks or prevents an adversary's attempts to achieve persistence or privilege escalation by abusing properties of adminCount.

#### Introduction

The adminCount attribute indicates that an object's access control lists (ACLs) have been changed by the system to a more secure setting since it is (or was) a member of a privileged or administrative group. On privileged user accounts, this attribute is set to 1. That disables inheritance on that object or account, and sets the security to be governed by the AdminSDHolder object. AdminSDHolder runs the SDProp process every hour to reset permissions to the configured set. If an adversary edits those permissions, they may get reverted back to a compromised state even after attempted remediation.

An adversary can modify the value of the adminCount attribute on any account to prevent password resets using default means, making it more difficult to remove their access to that account. They may also modify the attribute for legitimate administrator accounts to prevent system administrators from performing their tasks successfully.

#### Preparation

- Review access control policies and determine which accounts or objects should have adminCount set to 1.

#### Risks

- Changing the adminCount attribute to 1 may affect inheritance of accounts. Be aware of what accounts may need to inherit permissions from organizational methods, as implementation of the inheritance may be difficult.

#### Guidance

Find all user accounts with adminCount set to 1 with the following command: `Get-aduser -Filter *  -prop admincount, Canonicalname | where admincount -eq 1 | select Name, SamAccountName, AdminCount, Canonicalname`.

- For all accounts that should not have this attribute set, reset it to 0.
- For any accounts that should have the attribute set but are not in the list, reset it to 1.

##### Monitor for attempts to reset the adminCount attribute from PowerShell

- Monitor all process command lines containing `admincount`.
- Monitor all process command lines containing `set-aduser`.

#### References

- Admin-Count attribute | <https://learn.microsoft.com/en-us/windows/win32/adschema/a-admincount>
- Learn to adjust the AdminCount attribute in protected accounts | <https://www.techtarget.com/searchwindowsserver/tutorial/Learn-to-adjust-the-AdminCount-attribute-in-protected-accounts>

### CM0126 : Reset Credentials for Local Administrator Accounts Twice

#### Details

* **ID:** CM0126
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Windows administration; local administrator accounts and repeated credential rotation

#### Intended Outcome

Resetting credentials for local administrator accounts twice blocks or prevents an adversary's initial access and persistence via local administrator accounts.

#### Introduction

Changing credentials of privileged accounts can remove adversary footholds in the network, but some operating systems store hashes of both the current and previous passwords. To flush all compromised credentials, two resets are required. 

Adversaries may use pass-the-hash or ticket attacks to grab hashes and continue authenticating even through a password reset.

#### Preparation

- Identify all local administrator accounts. 
- Identify the organization's password policy.

#### Risks

- Lockout of local administrative accounts is likely if proper documentation of password resets is not conducted or policy is not followed.

#### Guidance

The password does not need time to replicate through the network and resets can be done right after the other. 

- Reset the password manually for all local administrator accounts. This can be done via PowerShell:
	- The `net user <username> *` command prompts a reset for the provided account. The command must be run on the machine that has the account.
	- If Local Administrator Password Solution (LAPS) is enabled, the `Reset-LapsPassword []` cmdlet will immediately reset the password of the account.  
- Via the Microsoft Entra administrator center:
	- Navigate to `Identity > Users > All users` and select the account of the local administrator.
	- Select `Reset Password`.

#### References

- Reset a user's password | <https://learn.microsoft.com/en-us/entra/fundamentals/users-reset-password-azure-portal>
- Reset-LapsPassword | <https://learn.microsoft.com/en-us/powershell/module/laps/reset-lapspassword?view=windowsserver2022-ps>
- Get started with Windows LAPS and Microsoft Entra ID | <https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-scenarios-azure-active-directory#update-a-password-in-microsoft-entra-id>

### CM0128 : Reset Credentials for Global and Domain Administrator Accounts Twice

#### Details

* **ID:** CM0128
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory/Entra ID administration; privileged accounts and repeated credential rotation

#### Intended Outcome

Resetting credentials for global and domain administrators twice prevents an adversary's persistence using compromised global or domain administrator accounts.

#### Introduction

Global and domain administrators have elevated privileges in a business environment, making them valuable targets for attackers. Changing credentials of privileged accounts can remove adversary footholds in the network, but some operating systems store hashes of both the current and previous passwords. To flush all compromised credentials, two resets are required. 

Adversaries may use pass-the-hash or ticket attacks to grab hashes and continue authenticating even through a password reset.

#### Preparation

- Identify all global and domain administrator accounts. Microsoft recommends not having more than 5 global administrators; this list should not be long. 
- Identify the organization's password policy.

#### Risks

- Only Global Administrators or Privileged Authentication Administrators can change passwords for Global Administrators. Ensure that the account used for password resets has at least those permissions. 
- Lockouts from administrative accounts is possible if the organization's password reset policies are not followed or in cases that proper documentation of password resets is not conducted.

#### Guidance

The password does not need time to replicate through the network and resets can be done right after the other. 

- Reset the password manually for all global and domain administrator accounts. 
- Via the Microsoft Entra administrator center, navigate to `Identity > Users > All users` and select the account of the global or domain administrator.
- Select `Reset Password`.

#### References

- Global Administrator | <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#global-administrator>
- Privileged roles and permissions in Microsoft Entra ID (preview) | <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/privileged-roles-permissions>

### CM0135 : Rebuild Group Managed Service Accounts \(gMSA\)

#### Details

* **ID:** CM0135
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; gMSA rebuilding and Key Distribution Service root keys

#### Intended Outcome

Rebuilding group managed service accounts (gMSA) prevents an adversary's attempts at initial compromise and privilege escalation by abusing gMSA.

#### Introduction

Group Managed Service Accounts (gMSA) are accounts used by services and often require elevated privileges in an environment. They are managed by the Active Directory (AD) itself, rather than by users. Passwords for gMSA are randomly generated every 30 days (by default; may be configured) by the key distribution service (KDS) from a set root key within the AD.

Adversaries can compromise managed accounts with pass-the-hash attacks or other exploits targeting the Lightweight Directory Access Protocol (LDAP) and use gMSA permissions to perform privileged actions. Resetting the password on the account is not always an effective mitigation, as attackers can launch a "Golden gMSA Attack" and calculate future as well as current gMSA passwords, as long as they have seen the root key once. To prevent this, rebuilding the accounts completely and generating a new root key is recommended.

#### Preparation

- Identify which machines need service accounts.
- Identify which services need accounts. 
- Ensure the Active Directory PowerShell module is installed on all machines that the service account needs access to. 
- Ensure process logging is enabled in the environment.

#### Risks

- Service accounts will be unavailable in the window of time between disabling them and rebuilding; consider performing the operation outside of active business hours or during slower hours. 
- After creating a root key, a domain controller will need at least 10 hours to allow all other domain controllers to synchronize replication before new gMSA can be created.
- Rebuilding the root key may cause issues where the old key continues to be used after deletion due to caching. Consider restarting the Key Distribution Service (KDS) on all domain controllers after recreation.

#### Guidance

##### Remove old gMSA

- Identify all gMSA with the `Get-ADServiceAccount -Filter *` command.
- Remove gMSA accounts with the `Remove-ADServiceAccount` cmdlet. 
- Remove old KDS root key. 

##### Build new gMSA

- Create new KDS root key with the `Add-KdsRootKey -EffectiveImmediately` cmdlet. 
- Restart all domain controllers to avoid caching and replication issues. 
- Create new security group for the accounts.
- Add all users and computers the managed accounts should have access to into the group. Computers may need to be rebooted before this change is applied. 
- Create accounts with the `New-ADServiceAccount` cmdlet; specify the newly created security group for password retrieval.
- Install the account with the `Install-ADServiceAccount` cmdlet.
- Optionally, give the accounts a Service Principal Name with the `setspn -a <SPN> <USER>` command; this will allow the account to authenticate using Kerberos. 

##### Monitor for gMSA enumeration techniques

- Monitor for process calls to BloodHound or Mimikatz.
- Monitor for the `Get-ADServiceAccount -Filter * -Properties * ` command.
- Monitor for suspicious PSExec or LDAP activity in the environment. 
- Monitor for access to LSA secrets or modification to the `HKLM\SECURITY\Policy\Secrets` registry key.

#### References

- Attacking Group Managed Service Accounts (gMSA) | <https://medium.com/@offsecdeer/attacking-group-managed-service-accounts-gmsa-5e9c54c56e49>
- Secure group managed service accounts | <https://learn.microsoft.com/en-us/entra/architecture/service-accounts-group-managed>
- Create the Key Distribution Services KDS Root Key | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/create-the-key-distribution-services-kds-root-key>

### CM0136 : Configure and Invalidate Relative ID \(RID\) Pools

#### Details

* **ID:** CM0136
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Examine, Disable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Active Directory administration; RID pool configuration and invalidation

#### Intended Outcome

Configuring and invalidating relative ID (RID) pools blocks or restricts an adversary's attempts to escalate privileges and achieve persistence by hijacking RID.

#### Introduction

A relative ID (RID) is a unique number assigned to an object in a domain, which is essential to distinguishing between different objects (such as user accounts or groups) within the same domain. Errors or misconfigurations of RID can cause misauthentication or integrity problems in the environment, such as errors during group or user creation, inability to move objects, or users being unable to authenticate.

Adversaries can change an account's RID to grant themselves administrative permissions by modifying the registry. Through this method, an adversary can maintain higher privileges and persistence in an environment using valid accounts. Changing a Guest account's RID (500) to an Administrator account's RID (501) is a common attack against RID, and grants adversaries escalated privileges.

#### Preparation

- Identify all domain controllers in the environment.

#### Risks

- After invalidating RID pools, subsequent attempts to create new objects or security principals may initially fail. Retry the operation: the second time should succeed due to reallocation of RID pools.

#### Guidance

##### Invalidate current RID pools

Administrator privileges are required to invalidate RID pools via PowerShell. 

- On each domain controller, use PowerShell to run the following script:
	```
	$Domain = New-Object System.DirectoryServices.DirectoryEntry
	$DomainSid = $Domain.objectSid
	$RootDSE = New-Object System.DirectoryServices.DirectoryEntry("LDAP://RootDSE")
	$RootDSE.UsePropertyCache = $false
	$RootDSE.Put("invalidateRidPool", $DomainSid.Value)
	$RootDSE.SetInfo()
	```
- Check event logs for event ID 16654 to ensure the command was successful. 

##### Configure RID pools

- Raise the value of available RID pools via adsedit and a calculator:
	- In the Server Manager, navigate to `Tools > ADSI Edit > Connect to` and select the Default Naming Context. 
	- Navigate to `CN=RID Manager$,CN=System,DC=<domain name>`. 
	- Select properties of `CN=RID Manager$`, select edit on the `rIDAvailablePool` attribute and copy the integer value into your clipboard. 
	- Add desired value to the copied integer (make sure to use scientific mode). 
	- Copy the new value back into the `rIDAvailablePool` attribute, click `Save` then click `Apply`. 

- Raise the value of available RID pools via LDP: 
	- In the command prompt, type `ldp` and hit Enter. In the dialog that pops up, navigate to `Connection > Connect type` and type the name of the RID manager.
	- Select `Connection > Bind > Bind with credentials` and enter administrative credentials. 
	- Navigate to `View > Tree > CN=RID Manager$,CN=System,DC=domain name > Browse > Modify`, and add the desired value to the current `rIDAvailablePool` value. Type the sum into the `Values` field. 
	- In the DN field, enter `cn=RID Manager$,cn=System,dc=<domain name>` and in the Edit Entry Attribute field, enter `rIDAvailablePool`.
	- Select `Run`, then `Close`.

#### References

- Security identifiers | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers#relative-identifier-allocation>
- Active Directory Forest Recovery - Invalidate the current RID pool | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-invaildate-rid-pool>
- Active Directory Forest Recovery - Raise the value of available RID pools | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-raise-rid-pool>
- Persistence - RID Hijacking | <https://pentestlab.blog/2020/02/12/persistence-rid-hijacking/>

### CM0153 : Implement Complex Password Policy for Cisco Devices

#### Details

* **ID:** CM0153
* **Version:** 0.1
* **Created:** 11 February 2025
* **Modified:** 18 March 2025
* **Countermeasure Type:** Enable
* **Status:** Active
* **Nice Work Role:** Network Operations (IO-WRL-004)
* **Skills & Knowledge:** Cisco network administration; password complexity and privileged access policies

#### Intended Outcome

Auditing passwords under robust password complexity requirements prevents adversary privilege escalation and persistence via abuse of privileged EXEC mode across Cisco devices.

#### Introduction

It is not uncommon for modern adversaries to obtain hashed passwords and sensitive authentication information from configuration files across Cisco network devices. The presence of passwords across network devices increases the risk of device exploitation. The National Security Agency informs that compromise of network devices is correlated with poor password choice, improper hashing of configuration files, and password reuse. By default, Cisco networking devices contain a plaintext configuration file that is loaded after the Cisco operating system boots. This configuration file contains sensitive data that controls the behavior of the Cisco device, the direction of traffic within a network, as well as user authentication information.

#### Preparation

- Determine the potential attack surface across the network by examining the quantity and complexity of passwords across network devices.
- Following NSA recommendation, break down all existent passwords into their respective Type classification (0, 4, 5, 6, 7, 8, 9).
- Document and retire all passwords that fit password type 0, 4, and 7 classification. Upgrade the passwords to Type 6, 8, or 9 classification if software and hardware permits.

#### Risks

- Improperly configuring passwords under faulty password policy can result in the usage of various passwords that fall into insecure Type 0, 4, and 7 categories.
- Weak password policy can incite network compromise if an adversary is able to brute force or break the password assigned to Cisco's privilege EXEC mode.

#### Guidance

##### Configure Password Policy in Privileged EXEC Mode

- In general, strong passwords are those that require considerable effort to be cracked and converted to plaintext. Complex password policy underlines the following features:
	- Passwords contain a combination of lowercase and uppercase letters, symbols, and numbers.
	- Passwords are at least 15 alphanumeric characters.
	- Passwords are NOT:
		- A keyboard walk
		- Equivalent to a user name
		- The default password
		- Redundant- the same as a password used anywhere else
		- Related to the network, organization, location, or other function identifiers
		- Derived from a dictionary or common acronym.
- The NSA specifically recommends that passwords are established under the following constraints:
    - Use Multi-factor authentication when feasible 
    - Apply Password Type 8 for passwords
    - Apply Password Type 6 for VPN keys 
    - Standardize creation of strong, unique passwords
    - Implement Privilege levels for least privilege 
- Password policy should be edited through the Cisco CLI to account for the aforementioned specifications:
	- `Router (config) #aaa new-model`
	- `Router (config) #aaa common-criteria policy policy_name`
	- `Router (config-cc-policy) #char changes <number>`
	- `Router (config-cc-policy) #max-length <number>`
	- `Router (config-cc-policy) #min-length <number>`
	- `Router (config-cc-policy) #numeric-count <number>`
	- `Router (config-cc-policy) #special-case <number>`
	- `Router (config-cc-policy) #exit`
	- `Router (config) #username user common-criteria-policy <policy_name> password <password_name>`
	- `Router (config) #exit`

- Executing the command lines above will edit password policy to require complex passwords for each user within the environment. The complexity of the password is adapted by the specifications made to the aforementioned attributes such as `max-length,` `numeric-count,` and `special-case.`

#### References

- Cisco Password Types: Best Practices | <https://media.defense.gov/2022/Feb/17/2002940795/-1/-1/1/CSI_CISCO_PASSWORD_TYPES_BEST_PRACTICES_20220217.PDF>

### CM0059 : Configure Tactical Privileged Access Workstation

#### Details

* **ID:** CM0059
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Privileged access administration; hardened admin workstations

#### Intended Outcome

Configuring a tactical privileged access workstation (PAW) enables privileged administrators to respond to an incident while minimizing the exposure of privileged administrator accounts.

#### Introduction

A privileged access workstation (PAWs) is a dedicated computer environment that allows accounts with elevated permissions, such as Tier-0 domain administrators, to access and configure highly-sensitive accounts, resources, and functions. PAWs are deployed to enforce the separation of security tiers.  Properly configured PAWs ensure the device, accounts, and tools exist within the same security tier, thus minimizing the potential attack surface.

If properly implemented, the tactical PAWs will enable privileged administrators to respond with the required degree of privilege while reducing the risk of exposure from other security tiers. Note that the tactical deployment of PAWs will not protect an environment from an adversary that has already achieved privileged access.

#### Preparation

- Ideally, PAWs will be configured prior to an incident as configuring dedicated PAWs can be time consuming. If this in not the case, PAWs will need to be rapidly configured with dedicated hardware and software to enable incident response and reduce exposure.

#### Risks

- Leveraging a fresh PAW to facilitate incident response may result in unforeseen difficulties, including software components breaking or security controls interfering with what a responder needs to accomplish to remediate the compromise.

#### Guidance

- Create a secure administrative Active Directory organizational unit (OU) structure to host the privileged access workstation (PAW).

- Implement Microsoft Windows Privileged Access Workstation (PAW) Security Technical Implementation Guides (STIG) to quickly minimize the attack surface area of PAWs. The Windows PAW STIG provides configuration and installation requirements for dedicated Windows workstations used exclusively for remote administrative management of designated high-value IT resources.

- Treat the PAW as if it were an air-gapped machine. This means ensuring all remote access is disabled and blocked to prevent unauthorized access.

- Configure the domain administrator account (or other accounts with similarly expansive privilege sets) to only permit authentication from the newly provisioned PAWs. Continue to abide by the principle of least privilege. 

- Ensure firewall rules permit only communications with the AD server and utilize a jump box / jump server between the PAW and compromised computing environment. All outbound connections to the Internet from the PAW should be blocked. 

- Ensure physical hardware supports the latest Trusted Platform Module and encryption.

- Require multi-factor authentication (MFA) for all accounts operating on PAW(s).

- Avoid the use of wireless network communications and rely on wired network connections wherever possible. 

- Document use of USB storage media or peripherals. Avoid reuse of peripherals that were ever used on the compromised computing environment.  

- Only run the necessary tooling to carry out system administration duties to minimize its attack surface. Adding unnecessary tools will risk introducing potential vulnerabilities to an otherwise secure workstation.

#### References

- Implementing a Zero Trust strategy after compromise recovery | <https://www.microsoft.com/en-us/security/blog/2022/09/14/implementing-a-zero-trust-strategy-after-compromise-recovery/>
- Privileged access: Strategy | <https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-strategy>
- Privileged access deployment | <https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-deployment>
- Microsoft Windows Privileged Access Workstation (PAW) STIG - Ver 2, Rel 3 | <https://public.cyber.mil/u_ms_windows_paw_v2r3_stig/>
- Using Privileged Access Workstations (PAWs) to Protect the Cloud | <https://www.beyondtrust.com/blog/entry/using-privileged-access-workstations-to-protect-the-cloud>

### CM0064 : Investigate Account Manipulation

#### Details

* **ID:** CM0064
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Examine
* **Status:** Active
* **Nice Work Role:** Incident Response (PD-WRL-003)
* **Skills & Knowledge:** Incident response; identity logs and account-change analysis

#### Intended Outcome

Investigating account manipulation detects and terminates adversary persistence and privilege escalation.

#### Introduction

Account manipulation efforts by an adversary is often evidenced by credential changes or unusual authentication traffic. The unauthorized modification of accounts allows an adversary to maintain access and escalate privileges within a compromised system. Investigation of credential change events is necessary when logs or network traffic evidence the manipulation of user accounts, passwords, and permissions that may enable an adversaries' persistent access of one or more accounts. 

Effective detection and investigation of unauthorized credential changes are vital to disrupting adversarial persistence capabilities and mitigating further damage to organizational resources via privilege escalation.

#### Preparation

- If not present, establish a comprehensive baseline of legitimate user account details, including history of legitimate user account credentials, access patterns, and expected behaviors.
- Ensure a process or system for managing account creation and modification exists within the domain. Ensure technical policies are in place that temper the usage of authorized access and privileged accounts.
- Ensure monitoring solutions such as EDRs and SIEMs are configured to properly alert on credential change or account manipulation events. Tailor monitoring towards out of cycle credential changes, failed login attempts, and unusual resource access.

#### Risks

- Full-scale investigation of authentication and account manipulation events introduces overhead to domain administrators on events that can otherwise be false positives. Configure monitoring solutions to exclude policy-regulated credential changes or account access events that fall within expected time constraints.

#### Guidance

##### Forensic Analysis

- Utilize forensic techniques such as open source intelligence to determine the origin of the credential access or logon event by pinpointing the IP address and type of device utilized.
- Cross reference the history and use case of the modified credentials to determine if a high frequency of modification is expected for the credentials.
- Isolate the affected system from the network after coming to a forensic conclusion.

##### Enforce Credential Policy

- If credential changes or access activity is deemed to be unauthorized, immediately initiate a password reset on the affected account.
- After each credential compromise event, it is recommended to increase password complexity and implement multi-factor authentication as part of organizational policy.
- Conduct regular review and update of security policies related to credential management.

##### Implement or Configure Monitoring

- Deploy real-time monitoring solutions such as Security Information and Event Management (SIEM) or Endpoint Detection Response (EDR) solutions to enable log-based analysis of credential modification events.
- Ensure credential change and authentication events are routed through IAM systems that enforce policy compliance and logging of administrative actions.

#### References

- Comprehensive Guide for Compromised Credential Detection | <https://www.silverfort.com/blog/detecting-compromised-credentials/>
- Detecting Post-Compromise Threat Activity in Cloud Environments | <https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-008a>

### CM0076 : Remove Adversary Certificates and Rotate Secrets for Applications and Service Principals 

#### Details

* **ID:** CM0076
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Disable, Refresh
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Cloud identity administration; certificates, secrets, and service principals

#### Intended Outcome

Removing adversary certificates and rotating secrets for applications and service principals terminates persistence via adversary-controlled credentials.

#### Introduction

Each application in Microsoft Entra ID is associated with a service principal and an application object.

- Service principals, also referred to as Enterprise Applications in the Azure Portal, are security identities or accounts used by applications in a tenant or directory to interact with Microsoft Azure via the Azure API. Service principals are local representations in a tenant and are based on application objects. 

- Application objects, (managed as App Registrations in the Azure Portal) are the global representation of an application across tenants and serve as a template for service principal objects. 

To authenticate to Microsoft 365 and access the API, applications have credentials (x509 certificates or secrets) associated with them.

Adversaries may add their own credentials to a service principal or application object to maintain persistent access to victim accounts and instances within the environment. Adversaries that add new certificates or secrets to an application object or service principal will possess the ability to perform API operations using the permissions that are assigned to it. By hijacking service principals and applications, adversaries can inherit permissions that enable them to access data normally protected by multi-factor authentication (MFA), such as the contents of a mailbox via Mail.Read, Mail.ReadWrite permissions.

Sophisticated adversaries may remove any adversary-controlled credentials after carrying out their objectives. Organizations should nonetheless investigate any lingering adversary-controlled credentials and increase security and monitoring of this attack technique in their cloud environment.

#### Preparation

- Connect to Azure and enumerate application objects and service principals, flagging those which are suspect. The identification of permission and credential changes to applications and service principals can be accelerated using [Sparrow](https://github.com/cisagov/Sparrow). Alternately, responders should investigate the existing capabilities of their SIEM and/or the applicability of [similar](https://github.com/mandiant/Mandiant-Azure-AD-Investigator) [forensic](https://cloudforensicator.com/) [tools](https://github.com/AzureAD/Azure-AD-Incident-Response-PowerShell-Module) to assist with detection and investigation of applications and service principals in Azure. Validate that an application or service principal is likely compromised by considering a service principal's creation date, user account that provided consent, and the permissions associated with the service principal. Consider whether it has illustrated any suspicious sign-on behavior, including login location, failures, timestamps, and frequency. Review Entra ID Audit log and Unified Audit logs. A compromised application object used for applications from additional organizations means an adversary will have access to these organization's data as well. 

- Accounts used to remove certificates and passwords from application and service principals should have the appropriate permissions, such as global administrator or security administrator.

- Because credential rotation for service principals is common as service principal certificates expire upon completion of their lifespan, leaning on existing change control processes to document rotation and distinguish valid from unusual credential rotation may help investigation and response.

#### Risks

- Removing credentials may prevent services from authenticating, inhibiting their functionality and thus disrupting business operations. Assess business impact prior to removing any credentials.

- Revoking refresh tokens will cause users to need to reauthenticate, risking additional disruption to business operations.

#### Guidance

This countermeasure assumes that a suspicious service principal or application object has been identified and a compromise has occurred. 

##### Managing Application and Service Principal Certificates and Rotating Secrets in Microsoft Azure

Service principals can be created, removed, and modified by using a number of different tools, including Microsoft Graph PowerShell, Graph API, Azure PowerShell, the Azure command-line interface (CLI), and the deprecated AzureAD PowerShell module.

Note that if an application object is modified, the changes will only show in its service principal object in the home tenant (where it was registered).

##### via Entra Admin Center

Application registrations and service principal credentials may be added and/or removed within the Microsoft Entra Admin Center under "Certificates & secrets."

###### via Microsoft Graph API

Credentials can be added and/or removed using the Graph API.

- [`servicePrincipal: removePassword`](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-removepassword?view=graph-rest-1.0&tabs=http) may be used to remove a secret from a service principal object.

- [`servicePrincipal: addPassword`](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-addpassword?view=graph-rest-1.0&tabs=http) may be used to add a secret to a service principal

Combining both effectively rotates the secret for the associated service principal. 

- [`servicePrincipal: removeKey`](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-removekey?view=graph-rest-1.0&tabs=http) may be used to remove a key from a Service Principal. 

- [`servicePrincipal: addKey`](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-addkey?view=graph-rest-1.0&tabs=http) may be used to add a key to a Service Principal. 

Combining these requests effectively rotates a specific service principal key.

###### via Azure CLI

- [`az ad sp credential reset`](https://learn.microsoft.com/en-us/cli/azure/ad/sp/credential?view=azure-cli-latest#az-ad-sp-credential-reset) can be used to reset a service principals password or certificate credential. 

- [`az ad sp credential delete`](https://learn.microsoft.com/en-us/cli/azure/ad/sp/credential?view=azure-cli-latest#az-ad-sp-credential-delete) can be used to remove a secret or certificate credential. 

###### via Azure PowerShell module

- [`Remove-AzADAppCredential`](https://learn.microsoft.com/en-us/PowerShell/module/az.resources/remove-azadappcredential?view=azps-0.10.0) can be used to remove credentials associated with one or more service principals.

- [`Remove-AzADApplication`](https://learn.microsoft.com/en-us/powershell/module/az.resources/remove-azadapplication?view=azps-11.6.0) deletes a specific Azure AD application.

- [`Remove-AzADSpCredential`](https://learn.microsoft.com/en-us/powershell/module/az.resources/remove-azadspcredential?view=azps-11.6.0) removes credentials associated with one or more service principal.

- [`Remove-AzADServicePrincipal`](https://learn.microsoft.com/en-us/powershell/module/az.resources/remove-azadserviceprincipal?view=azps-11.6.0) deletes a specific service principal.

##### Revoke All Refresh Tokens

After removing adversary-controlled certificates and rotating secrets associated with applications and service principals, all associated refresh tokens should be revoked. Like the prior instructions, this may be accomplished through multiple channels, such as Graph or the Azure PowerShell module. 

###### via Microsoft Graph API

- [`user: invalidateAllRefreshTokens`](https://learn.microsoft.com/en-us/graph/api/user-invalidateallrefreshtokens?view=graph-rest-beta&tabs=http) revokes all refresh tokens issued to applications (beta version as of May 2024)

###### via Azure PowerShell module

- [`Revoke-AzureADUserAllRefreshToken`](https://learn.microsoft.com/en-us/powershell/module/azuread/revoke-azureaduserallrefreshtoken?view=azureadps-2.0) revokes existing refresh tokens.

###### Verify that Application Objects and Service Principals are removed from environment

As part of remediation, if any application objects or service principals are removed from the environment, confirm they are removed and monitor for unexpected changes to applications in Azure.

#### References

- Application and service principal objects in Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals>
- Securing service principals in Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/architecture/service-accounts-principal>
- Microsoft Entra security operations guide for applications | <https://learn.microsoft.com/en-us/entra/architecture/security-operations-applications>
- How adversaries use Entra ID service principals in business email compromise schemes | <https://redcanary.com/blog/threat-detection/entra-id-service-principals/>
- Compromised and malicious applications investigation | <https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-compromised-malicious-app>
- Remediation and Hardening Strategies for Microsoft 365 to Defend Against UNC2452 | <https://www.mandiant.com/sites/default/files/2021-11/wp-m-unc2452-000343.pdf>
- Microsoft Entra recommendation: Renew expiring service principal credentials | <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/recommendation-renew-expiring-service-principal-credential>
- Microsoft Entra recommendation: Renew expiring application credentials | <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/recommendation-renew-expiring-application-credential>
- Sparrow | <https://github.com/cisagov/Sparrow>
- Mandiant Azure AD Investigator | <https://github.com/mandiant/Mandiant-Azure-AD-Investigator>
- Cloud Forensics using Hawk | <https://cloudforensicator.com/>
- Azure AD Incident Response PowerShell Module | <https://github.com/AzureAD/Azure-AD-Incident-Response-PowerShell-Module>
- servicePrincipal: removePassword | <https://learn.microsoft.com/en-us/graph/api/serviceprincipal-removepassword?view=graph-rest-1.0&tabs=http>
- servicePrincipal: addPassword | <https://learn.microsoft.com/en-us/graph/api/serviceprincipal-addpassword?view=graph-rest-1.0&tabs=http>
- servicePrincipal: removeKey | <https://learn.microsoft.com/en-us/graph/api/serviceprincipal-removekey?view=graph-rest-1.0&tabs=http>
- servicePrincipal: addKey | <https://learn.microsoft.com/en-us/graph/api/serviceprincipal-addkey?view=graph-rest-1.0&tabs=http>
- az ad sp credential reset | <https://learn.microsoft.com/en-us/cli/azure/ad/sp/credential?view=azure-cli-latest#az-ad-sp-credential-reset>
- az ad sp credential delete | <https://learn.microsoft.com/en-us/cli/azure/ad/sp/credential?view=azure-cli-latest#az-ad-sp-credential-delete>
- Remove-AzADAppCredential | <https://learn.microsoft.com/en-us/PowerShell/module/az.resources/remove-azadappcredential?view=azps-0.10.0>
- Remove-AzADApplication | <https://learn.microsoft.com/en-us/powershell/module/az.resources/remove-azadapplication?view=azps-11.6.0>
- Remove-AzADSpCredential | <https://learn.microsoft.com/en-us/powershell/module/az.resources/remove-azadspcredential?view=azps-11.6.0>
- Remove-AzADServicePrincipal | <https://learn.microsoft.com/en-us/powershell/module/az.resources/remove-azadserviceprincipal?view=azps-11.6.0>
- user: invalidateAllRefreshTokens | <https://learn.microsoft.com/en-us/graph/api/user-invalidateallrefreshtokens?view=graph-rest-beta&tabs=http>
- Revoke-AzureADUserAllRefreshToken | <https://learn.microsoft.com/en-us/powershell/module/azuread/revoke-azureaduserallrefreshtoken?view=azureadps-2.0>

### CM0111 : Enable Multiple Administrative Approval \(MAA\) for Access Policies

#### Details

* **ID:** CM0111
* **Version:** 1.0
* **Created:** 14 March 2025
* **Modified:** 14 March 2025
* **Type:** Enable
* **Status:** Active
* **Nice Work Role:** Systems Administration (IO-WRL-005)
* **Skills & Knowledge:** Microsoft Intune administration; access policies and multiple administrative approval

#### Intended Outcome

Enabling multiple administrative approval (MAA) across Microsoft access policies restricts an adversary from compromising a domain/administrative account to achieve privilege escalation and persistence.

#### Introduction

It is important to apply secure access policies to standalone or active directory Microsoft accounts. Multiple administrative approval (MAA) is a best practice relevant to Microsoft Intune that requires a second administrative account to be used in approving a configuration change against a specific account. When MAA is properly implemented, a configuration change to a tenant resource that is protected by MAA won't be applied until a different account explicitly approves the change. In the context of Intune tenants, access policies support resources such as apps, scripts, and other MAA policies.

#### Preparation

- Take inventory of all account types and administrative accounts that exist within the environment/tenant.
- Ensure that at least two administrator accounts are present in order to allow operation of MAA access policies.
- Accounts used in the creation of access policies must be assigned the appropriate "Intune Service Administrator" or "Azure Global Administrator" role.
- Ensure that the account(s) that will approve access policies are delegated to the approver group assigned to the access policy for a specific resource (app, script, or access policy).

#### Risks

- Modification of access policies to implement MAA may lead to misconfigured resources or improperly defined access policies.
- Introducing MAA to access policies requires approving entities for any attempted changes against resources or other access policies. This introduces delay to the processing of configuration changes.
- Improper delegation of admin accounts to the approval group/role may cause unwarranted changes such as unauthorized script or app deployments.

#### Guidance

##### Create an MAA Access Policy

*Per Microsoft Documentation*

1. To create an access policy, in the Microsoft Intune admin center (<https://go.microsoft.com/fwlink/?linkid=2109431>), go to **Tenant administration** -> **Multi Admin Administration** -> **Access policies** and select **Create**.
    
2. On the _Basics_ page, provide a _Name_, and optional _Description_, and for _Profile type_ select from available options. Each policy supports a single profile type.
    
3. On the _Approvers page_, select **Add groups** and then select a group as the group of approvers for this policy. More complex configurations that exclude groups aren't supported.
    
4. On the _Review + Create_ page, review, and then save your changes. After Intune applies this policy, configurations for the protected profile type will require multiple admin approvals.

- When creating and implementing an MAA access policy, it is important to define clear approval processes to minimize delays in the processing of configuration changes. Establishment of Role-Based Access Control (RBAC) is recommended to mitigate the potential for damage caused by improper delegation of admin accounts to the approval group.

##### Submit a Resource Configuration Request under MAA

- Once MAA is enabled, requests must be submitted and approved before a resource can be created or edited.

- When submitting a request, standard procedure for creation/editing of a resource within Microsoft Intune should be followed, up until the final page before changes are saved.

- Add details to the *Business justification* field before submitting a request.

- The status of pending requests can be monitored in the Microsoft Intune admin center by going to **Tenant administration > Multi Admin Approval > My requests**.

- Requests will remain here, pending approval by anyone within the known list of approvers. Requests can be cancelled before approval by selecting it from **My requests > click Cancel request**.

##### Approve a Resource Configuration Request under MAA

1. To find requests to approve, in the Microsoft Intune admin center (<https://go.microsoft.com/fwlink/?linkid=2109431>) go to **Tenant administration** > **Multi Admin Administration** > **Received requests**.
    
2. Select the _Business justification_ link for a request to open the review page where you can learn more about the request, and manage approval or rejection.
    
3. After reviewing the details, enter relevant details in the Approver notes field, and then select **Approve request** or **Reject request**.
    
4. After you approve a request, the requestor needs select **Complete**. Intune will process the change, and changes the status to _Completed._ Verify the approval succeeded (or failed) by reviewing the console notification upon completion.
    
    To verify if the approval succeeded (or failed), look at the notifications in the Intune admin center. A message shows if the approval succeeded or failed.

#### References

- Use Access Policies to require multiple administrative approvals | <https://learn.microsoft.com/en-us/mem/intune/fundamentals/multi-admin-approval>

- Avenues to Compromise - Microsoft | <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/avenues-to-compromise>

- Microsoft Intune securely manages identities, manages apps, and manages devices | <https://learn.microsoft.com/en-us/mem/intune/fundamentals/what-is-intune>

### CM0156 : Audit and Restrict Cisco CLI Privileges

#### Details

* **ID:** CM0156
* **Version:** 0.1
* **Created:** 11 February 2025
* **Modified:** 18 March 2025
* **Countermeasure Type:** Examine, Enable
* **Status:** Active
* **Nice Work Role:** Network Operations (IO-WRL-004)
* **Skills & Knowledge:** Cisco network administration; CLI privilege levels and command authorization

#### Intended Outcome

Restricting command line execution across Cisco devices to privileged levels prevents adversary objectives in privilege escalation and discovery by accessing running device configurations.

#### Introduction

Cisco devices have 16 privilege levels (0-15) that vary permissioned usage of the command line from only five commands (Level 0), all the way up to complete administrative control of the Cisco device (Level 15). Restricting access to specific commands through privileged EXEC mode can prevent certain users from accessing the running configuration file which contains sensitive information such as settings for interfaces, routing protocol information, along with network security features. If an adversary is able to access the running configuration file(s) of the network device, modifications and querying of the file(s) is likely to occur which can lead to unwarranted export of data and credentials. To provide an example of an attacker's malicious modification actions: an attacker may use the `copy` command to transfer a network configuration file between memory locations or network servers that are unauthorized to receive another device's configuration file(s) such as `running-config` or `startup-config.` Privileged EXEC mode exists to prevent this potential for abuse, by requiring a user to supply a password for entry and access to higher-level configuration commands.

#### Preparation

- Determine the potential attack surface across the network by examining the quantity and complexity of passwords across network devices.
- Following NSA recommendation, break down all existent passwords into their respective Type classification (0, 4, 5, 6, 7, 8, 9).

#### Risks

- Adjusting permissions surrounding privileged modes through the Cisco CLI can introduce access and configuration limitations to Cisco network devices.

#### Guidance

##### Enforce Privilege Levels to Restrict Access

- Network administrators should customize privilege levels to restrict the execution of specific commands.
- Privilege levels can be created at a command-specific level. 
	- Example:
	  - `Router (config) # privilege_mode level [0-15] command_string`
	  - `Router (config) # enable secret level [0-15] password_string`
	  - `Router (config) # exit`

- Executing these commands will allow the user to specify a privilege level (0-15) to assign to the desired command (`command_string`). An encrypted password can then be applied for the assigned privilege level, such that the user must supply the assigned `password_string` when attempting to execute the `command_string`.

#### References

- Cisco Password Types: Best Practices | <https://media.defense.gov/2022/Feb/17/2002940795/-1/-1/1/CSI_CISCO_PASSWORD_TYPES_BEST_PRACTICES_20220217.PDF>



#### Contact Info

Contact CISA at contact@cisa\.dhs\.gov for questions about this tool\. Visit the CISA Incident Reporting System \(https://myservices\.cisa\.gov/irf\) to securely report cyber incidents to CISA\.

#### Disclaimer

COUN7ER\, including its playbook\, strategies\, countermeasures\, guidance\, or any other content\, is for general informational purposes only\. Using or applying content from COUN7ER may inhibit device or system functions or cause system or device failure\. Users assume all risks from the use of COUN7ER\. In no event shall the United States Government be liable for any damages arising or associated with anyone’s use of or reliance on COUN7ER\. All trademarks are the property of their respective owners\, and CISA does not endorse\, recommend\, or favor any product\, service\, or vendor regardless of any specific reference\.

