![building wazuh rules screenshot 1](images/building-wazuh-rules-01.png)
# Introduction

In the previous topic, [Exploring Wazuh](https://tryhackme.com/room/exploringwazuh), you learned about basic Wazuh concepts: decoders and rules. Out of the box, Wazuh has a comprehensive set of pre-configured rules, but there are still scenarios or risks unique to an organization that these rules may not cover. To compensate for this, organizations can create custom alert rules, which is the focus of this material.
## Learning Objectives

- Learn how important data is extracted from logs using Decoders
- Learn how alerts are triggered using custom Wazuh Rules
- Learn how to add new rules to extend detection capabilities
- Learn how to simulate a real-world attack to test existing rules

# Decoders

## Data Parsing

Wazuh can ingest logs from many sources and generate alerts based on their contents. Common formats like JSON, CSV, EVTX, and Syslog are supported out of the box. However, you may encounter logs in an unsupported format, such as the custom web access logs for the xyz website below. Wazuh won't know how to read such logs, so you'd need to build a custom **decoder**.
```
02/oct/2026 12:03:46 WEB xyzweb.com 204.05.10.97 "GET /index.php HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
```
## Understanding Decoders

To process the raw events and make them available for use in rules and dashboards, Wazuh uses decoders. Decoders are configurable event processors that use regex to extract fields and their values. Below is a custom decoder built for the web page logs, divided into three blocks:

Custom Decoder Example (local_decoder.xml)

```xml
<decoder name="xyz-web">
    <prematch>^\d+/\w+/\d+ \d+:\d+:\d+ WEB</prematch>
</decoder>

<decoder name="xyz-web">
    <parent>xyz-web</parent>
    <regex>^\S+ \S+ WEB (\S+) (\S+)</regex>
    <order>website, srcip</order>
</decoder>

<decoder name="xyz-web">
    <parent>xya-web</parent>
    <regex offset="after_regex">"(\w+) (\S+) \S+" (\d+) (\d+) "(\S+)" "(\S+)"</regex>
    <order>method, url, status, bytes, referer, useragent</order>
</decoder>
```

Let's break down the three blocks of the **xyz-web** decoder:

| Tag                  | Purpose                                                                                                                                                                                                                                         |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<decoder name="x">` | Name of the decoder. For readability, complex decoders can be split into multiple blocks with the same name, such as we did for xyz-web                                                                                                         |
| `<parent>`           | Name of the parent decoder. Useful for [sibling](https://documentation.wazuh.com/current/user-manual/ruleset/decoders/sibling-decoders.html) decoders or when many children decoders (e.g., sysmon/security) inherit one parent (e.g., windows) |
| `<prematch>`         | Regex pre-filter for optimization. If it matches, decoders start data processing                                                                                                                                                                |
| `<regex>`            | Extracts data using regex. Any string inside parentheses is captured (e.g., `(\S+)`)                                                                                                                                                            |
| `<order>`            | Maps captured groups to field names (e.g., `srcip`)                                                                                                                                                                                             |

## Decoding Step by Step

The log entry at the beginning of this task shows a GET request to the xyz website. It contains many different fields, all of which are useful and should be extracted. While the extraction can be merged into a single decoder block, we split it into three parts for readability: the first checks if the event prefix matches the expected format, and the remaining two extract the fields using regular expressions. Below are step-by-step actions performed by the decoder:

1. The first block verifies the entry starts with an expected pattern:
    1. **Regex**: `^\d+/\w+/\d+ \d+:\d+:\d+ WEB`
    2. **Matches**: `02/oct/2026 12:03:46`
    3. **Result**: Match is verified, continuing to #2
2. The second block extracts hostname and source IP:
    - **Regex**: `^\S+ \S+ WEB (\S+) (\S+)`
    - **Matches**: `02/oct/2026 12:03:46 WEB **xyzweb.com** **204.05.10.97**`
    - **Extracts**: `website=**xyz.com**, srcip=**204.05.10.97**`
3. The third block continues the extraction of other fields:
    - **Regex**: `"(\w+) (\S+) \S+" (\d+) ...`
    - **Matches**: `"**GET** **/index.php** HTTP/1.1" **200** ...`
    - **Extracts**: `method=**GET**, url=**/index.php**, status=**200** ...`

Eventually, Wazuh puts the extracted fields into JSON and saves the event for further rule processing:

Decoder Results

```json
{
    "website": "xyzweb.com",
    "srcip": "204.05.10.97",
    "method": "GET",
    "status": "200",
    "bytes": "1024",
    "referer": "-",
    "useragent": "Mozilla/5.0",
    "url": "/index.php"
}
```
## Testing Decoders

In Wazuh, you can test decoders interactively. Open **Server Management** > **Ruleset Test**.  
Once in there, paste the raw web logs from the beginning of this task and click **Test**
![building wazuh rules screenshot 2](images/building-wazuh-rules-02.png)

You will see that no decoder matched. Let's create a new one in **Server Management** > **Decoders**.  
Once in there, search for **local_decoder.xml** and open it. This is the file for your custom decoders.

![Wazuh decoders.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1775082357162.png)

Paste the decoder blocks from this task, click **Save**, and then **Reload** to apply the changes.  
Now, come back to **Ruleset Test**, click **Clear session**, and try again. The logs should be decoded! 

![Wazuh ruleset test.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1775082357280.png)

All future events from the this website will now be processed using the custom decoder, allowing them to be parsed into specific fields, such as **srcip** and **method**. This is important because Wazuh rules can only operate on decoded data. Repeat the steps outlined above to answer the questions and proceed to the next task.

# Wazuh Rules

## Wazuh Rules

Once decoders are ready, it's time to write some rules! The rules contain conditions to detect specific events using data extracted from decoders. Wazuh ships with hundreds of prebuilt rules, such as the Sysmon ruleset from [GitHub](https://github.com/wazuh/wazuh/blob/master/ruleset/rules/0330-sysmon_rules.xml), but they are **not sufficient** for mature security teams. To compensate for this, let's review two custom rules: one that detects all Sysmon/1 events, and another that alerts on **whoami**, a commonly abused discovery command:

Two Custom Sysmon Rules

```xml
<rule id="184680" level="0">    <match>Microsoft-Windows-Sysmon/Operational: INFORMATION(1)</match>
    <description>Sysmon - Event 1</description>
    <group>sysmon_event1,</group>
</rule>

<rule id="184690" level="12">
    <if_group>sysmon_event1</if_group>
    <field name="sysmon.image">whoami.exe</field>
    <description>Sysmon - Whoami Command</description>
    <mitre><id>T1033</id></mitre>
    <group>pci_dss_10.6.1,pci_dss_11.4,...</group>
</rule>
```

A rule block has multiple options. In this case, the options that interest us at this moment are the following:

|Option|Description|
|---|---|
|`rule.id`|Unique rule ID|
|`rule.level`|Rule severity from 0 to 15. If the event fits under multiple rules, the one with the highest severity is generated|
|`if_group`/`if_sid`|Specifies that the rule will trigger only when the event has already matched a specific rule group or ID|
|`match`/`field.name`|Specifies the actual rule query by matching full event content or field names with regular expressions|
|`mitre`/`group`|Contains a list of MITRE techniques, compliance tags, or groups that the rule belongs to|

Rules in Wazuh are hierarchical. A parent rule defines base conditions, and child rules, like our **whoami** detector, extend them with more specific logic using **if_group** or **if_sid**. The parent is typically level 0, while children carry the actual severity. Refer to the Wazuh levels below, or check out the [documentation](https://documentation.wazuh.com/current/user-manual/ruleset/rules/rules-classification.html) for more details:

- **0**: Ignored, such rules do not generate alerts in the Wazuh Dashboard
- **1-6**: Regular system events, such as process creation, login, web request
- **7-11**: Notable events or security notifications (e.g., low-priority IDS alerts)
- **12-14**: High-severity events or attack indicators (e.g., suspicious process)
- **15**: Critical alerts that require your immediate attention and response

## Testing Rules

Continue with the TryHackMe web event source from the previous task, but now use these events:

TryHackMe Access Logs Example

```plaintext
29/Mar/2025 13:36:36 WEB tryhackme.com 203.45.12.88 "GET /index.php HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
29/Mar/2025 13:37:12 WEB tryhackme.com 91.108.4.201 "POST /admin/login.php HTTP/1.1" 200 1854 "-" "curl/7.68.0"
29/Mar/2025 13:40:18 WEB tryhackme.com 77.83.142.33 "GET /contact.php HTTP/1.1" 200 512 "-" "Mozilla/5.0"
```

Let's say you want to detect a successful login to the admin page. For this, you need two rules.

- The first rule captures logs parsed by the **thm-web** decoder (**level=0**)
- The second detects and alerts on every admin page login (**level=12**)

Two Custom Web Rules

```xml
<rule id="200000" level="0">
    <decoded_as>thm-web</decoded_as>
    <description>Custom - THM Web Request</description>
    <group>web</group>
</rule>

<rule id="200001" level="12">
    <if_sid>200000</if_sid>
    <status>200</status>
    <url>/admin/login.php</url>
    <field name="method">POST</field>
    <description>Custom - THM Admin Page Login</description>
    <mitre><id>T1078</id></mitre>
    <group>alert,web</group>
</rule>
```

Before testing in Wazuh, note that **status** and **url** filters don't follow the **`<field name="x">`** format. Wazuh reserves certain field names, such as **status**, **url**, **user**, and **srcip**, so they require dedicated tags, such as **`<status>`** and **`<url>`**. Beyond that, the syntax should be familiar to you: all field names come directly from the decoder.
Next, upload the rules to the **local_rules.xml** file via **Server Management** > **Rules**:

![Wazuh custom rules.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1775083787610.png)

Finally, paste the events into the **Ruleset Test**, clear the session, and verify if any rules matched.  
In the output, you should see that one out of three events matched the level 12 rule:

![Wazuh ruleset test.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1775083787886.png)

Once rules are saved, they will analyze all incoming logs and generate alerts on every match.  
Check out the **Explore** > **Discover** page in Wazuh to see the alerts coming from real endpoints.
# Advanced Rules

## CDB Lists (Lookups)

CDB (constant database) is a file on the Wazuh server that contains enrichment fields or indicators of compromise. For enrichment, such files may contain Windows event code descriptions or asset inventory mappings. For threat intel, they may contain malicious IPs, domains, or file hashes. You can write a detection rule whenever a field from the event matches one of the CDB lists:

CDB Rule Example

```xml
<rule id="200002" level="15">
    <if_sid>200000</if_sid>
    <list field="srcip" lookup="address_match_key">etc/lists/malicious-ioc/malicious-ip</list>
    <description>SOC Alert - THM Web Request From Bad IP</description>
    <mitre><id>T1071</id></mitre>
    <group>alert,web,cti</group>
</rule>
```

The rule above is a classic example of using CDB lists. The rule:

1. Expands the rule with ID 200000 that you applied in the previous task
2. Uses a CDB list located at `[/var/ossec/]etc/lists/malicious-ioc/malicious-ip`
3. Compares the srcip field from the event with every malicious IP within the CDB list
4. If there is a match, it generates a level 15 alert (Critical severity)

## Frequency-Based Rules

Classic field-matching rules work for independent events, but it is often necessary to alert on suspicious sequences of events, such as brute-force or DoS attacks. You can do it in Wazuh by using the **frequency** and **timeframe** rule properties. For example, the rule below is triggered if there are 3 failed logins within 60 seconds:

Frequency-Based Rule

```xml
<rule id="200003" level="12">
    <if_sid>200000</if_sid>
    <status>401</status>
    <url>/admin/login.php</url>
    <field name="method">POST</field>
    <description>Custom - THM Admin Page Failure</description>
    <group>alert,web</group>
</rule>

<rule id="200004" level="15" frequency="3" timeframe="60">
    <if_matched_sid>200003</if_matched_sid>
    <same_srcip />
    <description>SOC Alert - THM Admin Page Bruteforce</description>
    <mitre><id>T1110</id></mitre>
    <group>alert,web,freq</group>
</rule>
```

The rule with ID 200004 works like this:

1. Checks if the event matches the conditions of rule 200003 (`<if_matched_sid>`)
2. Groups matched events into buckets by the srcip field (`<same_srcip />`)
3. Alerts every time the bucket has 3 events within 60 seconds (`frequency="3"`, `timeframe="60"`)
4. Comparing the rule above to Splunk's SPL, it is very similar to:  
    `index=web method=POST status=401 url=/admin/login.php   | bin _time span=60s   | stats count by _time, srcip   | where count > 3`

## Rule Pitfalls

Continuing the frequency-based rules topic, how would Wazuh log **8** login failures from a single IP?

- **Option A**: 8 Admin Page Failure (200003) alerts + 1 Admin Page Bruteforce (200004) alert
- **Option B**: 8 Admin Page Failure (200003) alerts + 2 Admin Page Bruteforce (200004) alerts
- **Option C**: 6 Admin Page Failure (200003) alerts + 2 Admin Page Bruteforce (200004) alerts

The correct answer is **Option C**. Wazuh works pretty simply: it generates at most one alert per event, so if there are 8 login failure events, it will generate eight alerts (or fewer, if some events didn't match any existing rules). For this scenario, if all 8 failures come from a single IP within 60 seconds:

|#1, #2|#3|#4, #5|#6|#7, #8|
|---|---|---|---|---|
|Two regular failure alerts; brute force counter is increased to 2.|Brute force counter hits the threshold, brute force alert is generated. The counter is then reset to 0.|Two regular failure alerts; brute force counter is increased to 2.|Brute force counter hits the threshold again and generates a new alert. The counter is then again reset to 0.|Two regular failure alerts; brute force counter is increased to 2.|

This logic may seem counterintuitive compared to other SIEM solutions and can be confusing when multiple rules "compete" to match the same event. To help reduce alert noise, Wazuh also provides an **ignore** property that suppresses repeated alerts. For example, `<rule id="x" ignore="300">` silences further alerts from the same rule for the next 5 minutes.

## Testing Advanced Rules

To answer the questions below, edit the **local_rules.xml** file and add the CDB and frequency-based rules:

![Wazuh rules.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1775166572676.png)

Then, open **Ruleset Test** and paste the TryHackMe web logs listed below.  
Don't forget to click **Clear session** whenever you make changes to the rules:

TryHackMe Access Logs Example

```plaintext
29/Mar/2025 13:37:13 WEB tryhackme.com 91.108.4.201  "POST /admin/login.php HTTP/1.1" 401 1854 "-" "curl/7.68.0"
29/Mar/2025 13:37:14 WEB tryhackme.com 91.108.4.201  "POST /admin/login.php HTTP/1.1" 401 1854 "-" "curl/7.68.0"
29/Mar/2025 13:37:15 WEB tryhackme.com 91.108.4.201  "POST /admin/login.php HTTP/1.1" 401 1854 "-" "curl/7.68.0"
29/Mar/2025 13:37:16 WEB tryhackme.com 45.227.253.11 "GET /index.php HTTP/1.1" 200 2738 "-" "Mozilla/5.0"
29/Mar/2025 13:37:17 WEB tryhackme.com 62.182.85.144 "GET /.env HTTP/1.1" 404 348 "-" "Mozilla/5.0"
29/Mar/2025 13:37:18 WEB tryhackme.com 158.51.96.38  "POST /utils/exec HTTP/1.1" 200 3212 "-" "python-requests/2.28.0"
```

# Mini-Challenge
## SOC Scenario

Your SOC has received a Wazuh level 15 alert about a brute-force attack on **rick.brown** user to the **SRV-JMP01** server. Open Discover, build the table as shown in the screenshot below, and start the threat investigation! To see the same results as in the screenshot, please follow these steps:

1. Apply this query: `rule.id: (160001 or 60122)`  
    (The query filters for two rules detecting failed logins)
2. Select the time: `Last 10 years`  
    (Or any other time range to include events for April 2026)
3. Build the table:  
    (You can add fields to the table by using the menu on the left)
    - `data.win.eventdata.targetUserName`
    - `data.win.system.eventRecordID`
    - `rule.description`

![A list of Wazuh events.](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1775089880794.png)

# Fine-Tuning

## Alert Exclusions

Handling false positives in Wazuh is different from handling them in Splunk or Elastic. Rather than adding NOT filters directly to a rule, exclusions are implemented as child rules with **level="0"**. Let's imagine a scenario below. The rule **100005** detects Auditd file creation events for files containing **malware** or **shell** keywords, and rule **100006** acts as an exclusion for it:

Auditd Rule Example (e.g., local_rules.xml)

```xml
<group name="audit,">
   <rule id="100005" level="12"> 
        <if_sid>100003</if_sid> 
        <field name="audit.file.name">malware|shell</field> 
        <description>Audit: $(audit.exe) created a suspicious file: $(audit.file.name).</description> 
        <group>audit_watch_write,</group> 
    </rule>

   <rule id="100006" level="0">
        <if_sid>100005</if_sid>
        <field name="audit.file.name">shell-checker-thm.sh</field> 
        <description>False positive. The script is used by our red team for testing.</description> 
        <group>audit_watch_write,</group> 
    </rule>
</group>
```

**How Wazuh processes exclusions**

1. Evaluates the conditions of rule **100005**
2. Checks for child rules and finds **100006**
3. Evaluates the conditions of rule **100006**
    - If matched, the event is mapped to rule **100006**. Since it has **level="0"**, the event is discarded.
    - If not matched, the event is mapped to rule **100005**, and a **level="12"** alert appears in Discover.

## Fine-Tuning

To modify or tune a built-in rule, avoid editing its original XML file directly, as it may be overwritten during a Wazuh update. Instead, copy the rule into your local rulefile (e.g., **overwrite_rules.xml**), keep the same rule ID, and use the overwrite property. For example, to extend the rule from the previous section with the detection of **dropper** and **linpeas** keywords, you can use the rule below. Keep in mind that any existing exclusions may also need to be revisited after tuning.

Fine-Tuning Rule Example (e.g., overwrite_rules.xml)

```xml
<group name="audit,">
   <rule id="100005" level="12" overwrite="yes"> 
        <field name="audit.file.name">malware|shell|dropper|linpeas</field> 
        <description>Audit: $(audit.exe) created a suspicious file: $(audit.file.name).</description> 
        <group>audit_watch_write,</group> 
    </rule>
</group>
```

# Conclusion

You should now know how to create custom rules to expand your organization's detection capabilities. You would need to make many rules to cover a wide range of attacks, but each is necessary to improve your security further. As a recap, we learned the following:

- How decoders extract essential data from logs
- How rules use extracted data from decoders
- How rules are triggered and in what order
- How to customize, test, and fine-tune rules