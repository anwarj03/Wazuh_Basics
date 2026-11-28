![exploring wazuh screenshot 1](images/exploring-wazuh-01.png)

# Introduction

Wazuh has come a long way since its early days as a basic intrusion detection system. Over the years, it has grown into a unified security platform that SOC analysts, sysadmins, and GRC teams can effectively use.

> [!Note ] Wazuh
> Wazuh is a free and open-source security platform that provides threat detection, integrity monitoring, incident response, and compliance capabilities. Wazuh can collect data from various sources, including logs, events, network traffic, and cloud metadata. It can automate response actions, such as blocking malicious traffic or isolating infected hosts.

## What Is Wazuh

Firstly, let's understand what Wazuh actually is. While it started as an [^1]EDR/[^2]HIDS-focused tool, Wazuh has grown into a unified security platform that combines endpoint detection and response, event management, [^3]vulnerability assessment, and cloud security monitoring under one roof. It goes well beyond traditional EDR by:

- Auditing devices for common vulnerabilities
- Monitoring for suspicious activity on the endpoints
- Visualizing complex events into neat dashboards and graphs
- Providing compliance reporting for frameworks like [^4]GDPR, [^5]HIPAA, and [^6]NIST

[^1]: Endpoint detection and response (EDR) is a series of tools that monitor devices for activity that could indicate a threat.

[^2]: Host Intrusion Detection System (HIDS) analyzes system state, system calls, file-system modifications, application logs, and other system activity.

[^3]: Scanning of a system or network for known vulnerabilities

[^4]: The General Data Protection Regulation (GDPR) is a regulation on information privacy in the European Union and the European Economic Area.

[^5]: Health Information Portability and Accountability Act (HIPAA). The primary law in the United States that governs the privacy of healthcare information

[^6]: National Institute of Standards and Technology (NIST). This organisation develops frameworks and policies for information security that is used all throughout the industry.

# Launsh Wazuh Server

## Wazuh Architecture

Founded in 2015, [Wazuh](https://wazuh.com/) is used across organizations of all sizes - from small businesses to large enterprises and government institutions. Wazuh operates on a manager and agent model. Simply put, there is one Wazuh server (**manager**) that stores and processes the data, and many hosts (**agents**) that send data to the manager. Let's look at this model in the diagram below:

![Data from four agents being sent to the Wazuh server.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1772666888916.png)

_We can see logs from four Agents being sent to the Wazuh server_

In more technical terms, the Wazuh server is a complex deployment consisting of multiple components: an indexer built on top of OpenSearch (a fork of Elasticsearch), a custom-built orchestrator (manager), Filebeat that sends data from the manager to the indexer, and a GUI built on top of OpenSearch dashboards.
## Lab Setup

Deploy the Wazuh management server: 
set your credentials : - Username: `**********`   - Password: `***************`

![exploring wazuh screenshot 2](images/exploring-wazuh-02.png)

Click Log in. Once you log in, you should see the Overview page:

![exploring wazuh screenshot 3](images/exploring-wazuh-03.png)

# Installing Wazuh Agents

## Wazuh Agents

Agents monitor the events that take place on the device, such as authentication and OS activities; they also audit the device for misconfigurations and much more.

![exploring wazuh screenshot 4](images/exploring-wazuh-04.png)

You should now see the main Agents menu. Feel free to explore the page, or see the instructions for deploying new agents. 
Wazuh agents support Windows, Linux, and MacOS, and are fairly easy to install by following the documentation.

![exploring wazuh screenshot 5](images/exploring-wazuh-05.png)

## Agent Groups

If you would deploy an agent, you'd need to specify the IP address of your Wazuh server, the agent name (typically the same as the hostname), and the group. The agents can be organized into groups, each of which can contain specific audit policies and logging settings. For example, a group named **CORP** for corporate servers and desktops, and **BYOD** for personal laptops.

![exploring wazuh screenshot 6](images/exploring-wazuh-06.png)
![exploring wazuh screenshot 7](images/exploring-wazuh-07.png)

# Configuration Assessment

## Wazuh and IT Hygiene

Once the agent is installed, Wazuh runs lots of security checks and collects a ton of information about the host. One of the most useful categories for IT is the IT Hygiene checks. 
Select the **YOUR-MACHIEN** agent, click **More**, and open the **IT Hygiene** section. Once you are there, you will see multiple tabs, such as:
- **System**: Hardware, hostname, network interfaces, and OS version
- **Software**: Installed programs, OS patches, and even browser extensions
- **Network**: Listening ports (e.g., [^7]RDP), vital for the Exposure Management
- **Identity**: Local users present on the device, including their privileges

![exploring wazuh screenshot 8](images/exploring-wazuh-08.png)
![exploring wazuh screenshot 9](images/exploring-wazuh-09.png)
![exploring wazuh screenshot 10](images/exploring-wazuh-10.png)

[^7]: Remote Desktop Protocol. Microsoft's built-in protocol for delivering a full graphical Windows session to a remote client over TCP 3389. Implemented by mstsc.exe (client) and TermService running under svchost.exe (server). Available on every modern Windows host and the dominant lateral movement method in real ransomware intrusions.

## Wazuh and CIS Benchmarks

Wazuh is capable of auditing and monitoring an agent's configuration with [^8]CIS benchmarks or even custom checklists. Take a look at the image below. When the Wazuh agent is installed on the Windows machine, it runs 347 CIS security checks (typically PowerShell commands) and verifies the results. You can use it to audit your devices for misconfigurations and prepare them for audit.
![exploring wazuh screenshot 11](images/exploring-wazuh-11.png)
![exploring wazuh screenshot 12](images/exploring-wazuh-12.png)

[^8]: CIS (Centre for Internet Security) is a non-profit organisation that helps collect and define standards that can be implemented as preventative measures against cyber attacks

# Vulnerability Detection

## Wazuh and Vulnerability Detection

Wazuh's **Vulnerability Detection** module is another powerful tool that can be used to periodically scan an agent for vulnerable applications. However, out of the box, it is arguably sensitive. Take, for example, the fresh Ubuntu server named **[^9]linux-server**. During the latest scan, Wazuh reported 1293 vulnerabilities, 3 of which are critical (you might see even more in your lab). While the information is technically correct, just a few of the reported vulnerabilities can be exploited, and IT administrators would need to decide what to patch on their own.

![exploring wazuh screenshot 13](images/exploring-wazuh-13.png)
![exploring wazuh screenshot 14](images/exploring-wazuh-14.png)

Wazuh reevaluates vulnerabilities from time to time and every time a new package is installed. You can sort and filter vulnerabilities based on various factors such as timestamp, CVE number, package, or description. For example, to filter for Linux kernel vulnerabilities, you should select the **linux-server** agent, go to the **Inventory** subtab, and filter for `package.name`:

![exploring wazuh screenshot 15](images/exploring-wazuh-15.png)
![exploring wazuh screenshot 16](images/exploring-wazuh-16.png)

For example the latest Notepad++ vulnerability found on the Windows agent is : ==🟡CVE-2026-25926==

[^9]: Linux is a command line operating system based on unix. There are multiple operating systems that are based on Linux.

# Logging and Reporting

The core Wazuh capability is to collect and parse security logs from the agents. With some tweaks, Wazuh becomes a powerful [^10]SIEM, similar to [^11]Elasticsearch and [^12]Kibana. Let's start by checking the authentication logs from the **linux-server**. First, open the **top-left menu** > **Explore** dropdown > **Discover** page. This is the panel where all raw logs can be viewed, including the configuration assessment and vulnerability detection results:
![exploring wazuh screenshot 17](images/exploring-wazuh-17.png)

Next, let's explore the Discover menu:
1. Index pattern selector and field search. Useful to learn which fields are present in the events.
2. Search query input and time selector. To view SSH logins, please apply these settings:  
    **Search query**: `decoder.name: sshd`**  
    Time range**: `Last 5 years`
3. The actual events. You can expand each event by clicking the toggle near the timestamp.

![exploring wazuh screenshot 18](images/exploring-wazuh-18.png)

## Logs vs Rules vs Alerts

In Wazuh, there is no concept of traditional SIEM logs. Instead, you define what logs will become alerts using Wazuh rules, and all non-matching events will be discarded. For example, the two SSH events you saw earlier were Wazuh alerts, generated by rule ID 5715. Wazuh has hundreds of prebuilt rules for different OS data sources, each having a level from 1 to 15, where 15 is the most critical alert possible. 

## Dashboards and Reports

While Wazuh has tons of prebuilt dashboards for routine tasks, you might want to create a custom one at some point. To begin with, you can open the **top-left menu** > **Explore** > **Visualize** > **Create Visualization**. For a quick demo, select **Pie**, choose the **wazuh-alerts-*** source, add the **Split slices** bucket, and aggregate by **agent.name**, as shown in the image below. Then, click **Update**. Don't forget to set the global time range to `Last 5 years`.
![exploring wazuh screenshot 19](images/exploring-wazuh-19.png)
![exploring wazuh screenshot 20](images/exploring-wazuh-20.png)
![exploring wazuh screenshot 21](images/exploring-wazuh-21.png)
![exploring wazuh screenshot 22](images/exploring-wazuh-22.png)

_Building custom visualizations_

You can combine multiple visualization panels into a single dashboard. You can explore the prepared **Demo Dashboard** by navigating to the **top-left menu** > **Explore** > **Dashboards** menu. The menu might be overwhelming at first, but overall, Wazuh has very powerful reporting capabilities.
![exploring wazuh screenshot 23](images/exploring-wazuh-23.png)

# Custom Log Collection

## Agent Configuration

Wazuh collects basic system logs by default, but that's usually not enough for mature [^13]SOC teams. To collect custom logs, you need to specify the requirements in the **Groups** menu, and they will automatically propagate to all active agents. I have already added two custom settings to the **default** group to collect **/var/log/auth.log** from Linux and MS Defender event logs from Windows agents. You can check it out by going to **Agents management** > **Groups** and clicking the pencil icon:
![exploring wazuh screenshot 24](images/exploring-wazuh-24.png)

You can add this section to monitor Sysmon events

```shell-session
<localfile os="Windows">
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## Wazuh Decoders

The agent configuration defines what to collect from the agents. Next, you need to instruct Wazuh on how to process (parse) the incoming raw data, as every source sends the events in its own unique format. The parsing instructions are called decoders, and there are hundreds of default decoders you can find in **Server management** > **Decoders** menu. Here is an example for Sysmon event code 1 for your reference:

A default Wazuh decoder for Sysmon event code 1

```shell-session
<decoder name="Sysmon-EventID#1">    
	<parent>windows</parent>    
	<type>windows</type>    
	<prematch>INFORMATION\(1\)\.+HashType</prematch>    
	<regex>Image: (\.*) \s*CommandLine: \.* \s*User: (\.*) \s*LogonGuid: \S* \s*LogonId: \S* \s*TerminalSessionId: \S* \s*IntegrityLevel: \.*HashType: \S* \s*Hash: (\S*) \s*ParentProcessGuid: \S* \s*ParentProcessID: \S* \s*ParentImage: (\.*) \s*ParentCommandLine:</regex>    
	<order>sysmon.image,srcuser,sysmon.hash,sysmon.parentImage</order>
</decoder>  
```

## Wazuh Rules

Next, the parsed logs must become alerts to be visible in the Wazuh dashboard. And to create alerts, you need to create Wazuh rules. For example, in order to monitor [^14]PowerShell execution on your agents, you will need two rules: the first to alert on all Sysmon event code 1 logs (`level="0"` means informational severity), and the second to alert on any PowerShell execution (`level="12"` means a high-importance event). You can see the existing rules in **Server management** > **Rules** menu.

Wazuh rules to detect PowerShell execution

```shell-session
<group name="sysmon,">  
	<rule id="184665" level="0">    
		<if_sid>18100</if_sid>    
		<match>Microsoft-Windows-Sysmon/Operational: INFORMATION(1)</match>    
		<description>Sysmon - Event Code 1</description>    
		<group>sysmon_event1,</group>  
	</rule>
	<rule id="255000" level="12">
	    <if_group>sysmon_event1</if_group>
	    <field name="sysmon.image">\\powershell.exe</field>
	    <description>Sysmon Alert - PowerShell Launch</description>
	    <group>sysmon_event1,powershell_execution,</group>
	</rule>
</group>
```

## Alert Notifications

Finally, you can configure notifications if some of your rules are triggered. In the simplest case, you can write a query `rule.level >= 12`, create an alert from it in **Explore** > **Alerting** menu, and then set up a notification channel (e.g., Slack message or email). You will receive a notification every time your query matches new events.

![Wazuh notification channels.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1773175053210.png)

# Unique Wazuh Features

## Explored Features

Let's summarize the Wazuh features we have explored. For IT and GRC, it's:

- **Vulnerability Detection** to track software vulnerabilities on the agents
- **Configuration Assessment** to track security misconfigurations on the agents
- **IT Hygiene** to view agent details and list installed apps and browser extensions 

There are also a few great features to make Wazuh a SIEM, such as:

- **Decoders and Rules** to ingest and monitor OS and application logs
- **Discover and Dashboards** to search and visualize the ingested logs

Now, let's explore less popular Wazuh features that you should definitely test yourself!

## Wazuh Active Response

In response to received events, Wazuh can send a response command ([Active Response](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/index.html)) to the agent: run a script, delete a file, block a network connection, and more. Just keep in mind that the response is executed with a delay (up to a few minutes), and therefore can't fully replace EDR features like real-time process kill or malware quarantine. Still, Active Response can be used as an RMM/MDM for mass software deployment or to support the existing AV/EDR solution.

![Data flow in Wazuh FIM.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1773176511728.png)

## File Integrity Monitoring

Many government regulations require organizations to monitor critical files for unauthorized changes, including OS configurations, application settings, and VPN profiles. Beyond compliance, companies may also need to enforce strict access controls on sensitive files such as SSH keys. Wazuh addresses both needs through its File Integrity Monitoring ([FIM](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)) module, which logs every modification to selected files and directories (as well as registry keys on Windows). Explore it yourself under **Endpoint Security** > **File Integrity Monitoring**!

![Wazuh FIM.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1773176513132.png)

## FIM and Malware Detection

Wazuh goes beyond basic file monitoring with two built-in malware detection features: **YARA** and **VirusTotal** integration. Whenever a monitored file is created or modified, Wazuh automatically scans it using your YARA rules and checks its hash against VirusTotal. A match triggers an alert and, optionally, an Active Response action to contain the threat. Note that you must bring your own YARA rules and VirusTotal key to make the features work.

## ![Data flow in Wazuh YARA integration.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1773176511591.png)

## Even More Features!

| Wazuh Feature        | Description                                                                                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cloud Security       | Wazuh supports log collection from AWS, Azure, GCP, M365, and GitHub out of the box, and provides nice inventory dashboards for each integration                  |
| Compliance Mappings  | Every event you receive from Wazuh can be mapped to MITRE ATT&CK, GDPR, PCI DSS, and other compliances. Default Wazuh rules already do this for you.              |
| Osquery Integration  | Wazuh can periodically run OSquery queries on the agents and centrally manage OSquery configuration. Extremely useful for custom IT/SOC checks!                   |
| Agentless Monitoring | Wazuh can run FIM checks via SSH, without the need for an agent. This is useful for monitoring firewalls (e.g., pfSense) where regular agents can't be installed. |
# Conclusion

Wazuh is a universal security solution that can fit different needs and be used by different teams. Try installing Wazuh in your home lab, that's pretty fun! Also, if you want to play with Wazuh without ingesting real logs, try ingesting the demo data via **Indexer management** > **Sample Data**. Just note that some datasets may require an Internet connection to be downloaded. 
Hope you enjoyed this!

![Wazuh sample data.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1773178354386.png)

[^10]: Security Information and Event Management system that is used to aggregate security information in the form of logs, alerts, artifacts and events into a centralized platform that would allow security analysts to perform near real-time analysis during security monitoring.

[^11]: Elasticsearch is a distributed, scalable, and highly available search engine. It is used to store and index data so that it can be quickly searched and analysed.

[^12]: Kibana is a web-based visualisation tool for exploring data stored in Elasticsearch. It can be used to create interactive dashboards and charts that help users to understand data.

[^13]: Security Operations Center (SOC) is a team of IT security professionals tasked with monitoring, preventing , detecting , investigating, and responding to threats within a company’s network and systems.

[^14]: PowerShell is a task automation and configuration management program from Microsoft, consisting of a command-line shell and the associated scripting language.
