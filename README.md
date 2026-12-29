
# 📋 System Log Assessment – Analyzing Logs for Potential Security Incidents

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red?style=for-the-badge)
![Log Analysis](https://img.shields.io/badge/Focus-System%20Log%20Analysis-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Ubuntu-E95420?style=for-the-badge)
![Monitoring](https://img.shields.io/badge/Monitoring-SIEM%20%26%20Log%20Management-orange?style=for-the-badge)

## 📌 Introduction

System logs are essential for monitoring operating system activities, troubleshooting technical issues, and identifying potential security incidents.

Linux systems generate logs that record important events, including:

- User authentication attempts.
- Successful and failed login activities.
- System startup and shutdown events.
- Service and application activities.
- Administrative operations.
- Network-related events.
- Security warnings and errors.
- Changes to system configurations.

Analyzing these records helps security analysts identify unusual behavior, investigate suspicious activities, and understand what happened on a system.

In this project, you will explore system log management and security monitoring using Rsyslog, Logwatch, Logrotate, Splunk, and the ELK Stack (Elasticsearch, Logstash, and Kibana).

You will learn how to collect, forward, organize, analyze, and visualize log data to support security monitoring and incident investigation.

## 🎯 Project Objectives

By completing this project, you will learn how to:

- Understand Linux system logging.
- Identify important Linux log files.
- Configure centralized logging using Rsyslog.
- Generate system activity reports using Logwatch.
- Manage log files using Logrotate.
- Monitor system logs using Splunk.
- Collect and process logs using Logstash.
- Store and search log data using Elasticsearch.
- Create log visualizations using Kibana.
- Identify suspicious authentication activities.
- Recognize unusual system behavior.
- Understand basic SIEM concepts.
- Prepare a system log analysis report.

## 📋 Prerequisites

Before starting this project, you should have:

- Basic knowledge of Linux operating systems.
- Familiarity with the Linux command line.
- Understanding of system logging concepts.
- Basic knowledge of networking and IP addresses.
- Understanding of file permissions and system services.
- Familiarity with HTTP and web interfaces.
- Basic understanding of cybersecurity concepts.

### Required Environment

| Component | Recommended Configuration |
|---|---|
| Operating System | Ubuntu 22.04 / 24.04 LTS |
| RAM | 8 GB or more for Elastic Stack |
| Processor | 2–4 CPU cores |
| Storage | 40 GB or more |
| User Account | Account with sudo privileges |
| Network | Local or isolated lab network |
| Virtualization | VirtualBox / VMware (optional) |

> [!NOTE]
> Rsyslog, Logwatch, and Logrotate can run comfortably on a basic Linux machine. Splunk and the Elastic Stack require additional memory and storage. For beginner practice, start with the first three exercises before deploying a full SIEM or log analytics platform.

## 🧰 Lab Setup and Required Tools

| Tool | Purpose | Official Resource |
|---|---|---|
| 📡 Rsyslog | Collect and forward system log messages. | https://www.rsyslog.com/ |
| 📊 Logwatch | Generate summarized reports from system logs. | https://sourceforge.net/projects/logwatch/ |
| 🔄 Logrotate | Rotate, compress, and manage log files. | https://github.com/logrotate/logrotate |
| 🔍 Splunk Enterprise | Collect, index, search, and monitor log data. | https://www.splunk.com/ |
| 📈 Elasticsearch | Store, index, and search log data. | https://www.elastic.co/elasticsearch |
| ⚙️ Logstash | Collect, process, and forward log data. | https://www.elastic.co/logstash |
| 📊 Kibana | Search and visualize data stored in Elasticsearch. | https://www.elastic.co/kibana |

## 📂 Understanding Linux System Logs

Before performing the exercises, become familiar with common Linux log locations.

| Log File / Location | Purpose |
|---|---|
| `/var/log/syslog` | General system messages on Ubuntu. |
| `/var/log/auth.log` | Authentication and authorization events. |
| `/var/log/kern.log` | Kernel-related messages. |
| `/var/log/dpkg.log` | Package installation and management activities. |
| `/var/log/ufw.log` | UFW firewall events, when logging is enabled. |
| `/var/log/boot.log` | Boot-related messages, when configured. |
| `journalctl` | Displays logs collected by systemd-journald. |

> [!IMPORTANT]
> Log locations depend on the Linux distribution and logging configuration. Some systems rely primarily on systemd-journald, while others also write traditional log files through Rsyslog.

### Useful Commands for Inspecting Logs

View recent system messages:

```bash
sudo tail -n 50 /var/log/syslog
```

View authentication logs:

```bash
sudo tail -n 50 /var/log/auth.log
```

Monitor system logs in real time:

```bash
sudo tail -f /var/log/syslog
```

View systemd journal entries:

```bash
sudo journalctl -n 50
```

View logs from the current boot:

```bash
sudo journalctl -b
```

Search for failed authentication attempts:

```bash
sudo grep -i "failed" /var/log/auth.log
```

## 🔄 System Log Assessment Workflow

The following diagram illustrates the complete log management and analysis process.

```mermaid
flowchart TD
    A["Linux System Activities"] --> B["Log Collection"]
    B --> C["Rsyslog"]
    C --> D["Centralized Log Storage"]
    D --> E["Log Processing"]
    E --> F["Logwatch Reports"]
    E --> G["Splunk"]
    E --> H["Logstash"]
    H --> I["Elasticsearch"]
    I --> J["Kibana"]
    F --> K["Security Log Analysis"]
    G --> K
    J --> K
    K --> L["Identify Suspicious Activities"]
    L --> M["Investigate Security Events"]
    M --> N["Prepare Assessment Report"]
```

# 🔬 Practical Exercises

## Exercise 1: Configuring Centralized Logging with Rsyslog

### 🎯 Objective

Configure Rsyslog to collect and forward system log messages to a centralized logging server.

Centralized logging allows administrators and security analysts to collect logs from multiple machines in one location.

This is useful for:

- Monitoring multiple Linux systems.
- Investigating authentication events.
- Identifying suspicious activities.
- Preserving logs outside individual systems.
- Supporting security incident investigations.

### Step 1: Understand the Lab Architecture

For this exercise, use two Linux virtual machines:

| Machine | Role | Example IP |
|---|---|---|
| Ubuntu VM 1 | Log Client | `192.168.56.101` |
| Ubuntu VM 2 | Log Server | `192.168.56.100` |

Replace these example addresses with the actual addresses assigned to your virtual machines.

The log client will forward messages to the log server.

### Step 2: Install Rsyslog

Run the following command on both machines:

```bash
sudo apt update
sudo apt install rsyslog -y
```

Check the service status:

```bash
sudo systemctl status rsyslog
```

If the service is not running:

```bash
sudo systemctl enable --now rsyslog
```

### Step 3: Configure the Log Server

On the Ubuntu VM acting as the log server, create a configuration file:

```bash
sudo nano /etc/rsyslog.d/10-receiver.conf
```

Add the following configuration:

```text
module(load="imudp")

ruleset(name="remote-logs") {
    action(type="omfile" file="/var/log/remote.log")
}

input(
    type="imudp"
    port="514"
    ruleset="remote-logs"
)
```

Save the file.

This configuration:

- Enables the UDP input module.
- Listens for incoming syslog messages on port 514.
- Stores received messages in `/var/log/remote.log`.

Restart Rsyslog:

```bash
sudo systemctl restart rsyslog
```

Verify the service:

```bash
sudo systemctl status rsyslog
```

### Step 4: Configure the Log Client

On the Ubuntu VM acting as the client, create:

```bash
sudo nano /etc/rsyslog.d/10-forward.conf
```

Add:

```text
action(
    type="omfwd"
    target="192.168.56.100"
    port="514"
    protocol="udp"
)
```

Replace the IP address with your actual log server address.

Restart Rsyslog:

```bash
sudo systemctl restart rsyslog
```

### Step 5: Configure the Firewall

If UFW is enabled on the receiving server, permit UDP traffic from the authorized client:

```bash
sudo ufw allow from 192.168.56.101 to any port 514 proto udp
```

Replace the client address with your actual lab client IP.

> [!WARNING]
> This exercise uses UDP syslog for simplicity. UDP does not provide reliable delivery or transport encryption. For production environments, prefer a properly configured TCP/TLS or RELP-based logging architecture, with network restrictions and appropriate certificate validation.

### Step 6: Generate a Test Log Message

On the client machine:

```bash
logger -t log-assessment "Centralized logging test message"
```

On the log server:

```bash
sudo tail -n 20 /var/log/remote.log
```

You should see the test message if forwarding is configured correctly.

### Step 7: Verify Centralized Logging

Check:

- Whether the Rsyslog service is running.
- Whether the client can reach the server.
- Whether the server is listening on port 514.
- Whether firewall rules permit the traffic.
- Whether the test message appears in the remote log file.

**Expected Output:**

- Rsyslog successfully installed.
- Remote log receiver configured.
- Client forwarding configuration completed.
- Test log message received by the centralized server.

Official documentation:

https://docs.rsyslog.com/doc/getting_started/forwarding_logs.html

---

## Exercise 2: Log Analysis and Reporting with Logwatch

### 🎯 Objective

Use Logwatch to generate summarized reports from Linux system logs.

Logwatch analyzes log files and provides readable summaries of system activities.

It can help identify:

- Failed login attempts.
- Successful authentication events.
- System service activities.
- Unusual system messages.
- Error and warning events.
- Other security-relevant activities.

### Step 1: Install Logwatch

Run:

```bash
sudo apt update
sudo apt install logwatch -y
```

Verify the installation:

```bash
logwatch --version
```

### Step 2: Generate a Daily System Log Report

Run:

```bash
sudo logwatch --detail high --range today --service all --output stdout
```

This command:

- Sets report detail to high.
- Selects today's log entries.
- Includes all supported services.
- Displays the report in the terminal.

### Step 3: Analyze Authentication Logs

Generate a report focused on authentication-related events:

```bash
sudo logwatch --detail high --range today --service pam_unix --output stdout
```

The exact service names available depend on your installed Logwatch configuration.

You can inspect the authentication log directly:

```bash
sudo grep -i "failed" /var/log/auth.log
```

Search for successful SSH authentication messages:

```bash
sudo grep -i "accepted" /var/log/auth.log
```

### Step 4: Save the Report

Save the generated report to a text file:

```bash
sudo logwatch --detail high --range today --service all --output file --filename /tmp/logwatch_report.txt
```

View the report:

```bash
less /tmp/logwatch_report.txt
```

### Step 5: Review the Findings

Look for:

| Log Activity | What to Investigate |
|---|---|
| Failed login attempts | Repeated authentication failures. |
| Successful SSH login | Unexpected access or unfamiliar accounts. |
| Sudo activity | Unusual privilege escalation. |
| Service failures | Unexpected service interruptions. |
| Account changes | Unapproved user or group modifications. |
| System errors | Repeated errors or unusual system behavior. |

### Step 6: Understand the Report

Example:

```text
System Log Summary

Authentication:
- Successful login events detected.
- Failed login attempts recorded.

System Services:
- Service activity summarized.
- Warning messages identified.

Security Review:
- Authentication events require review.
- Unexpected activities should be investigated.
```

The above output is illustrative.

**Expected Output:**

- Logwatch installed successfully.
- Daily system activity report generated.
- Authentication-related events reviewed.
- Suspicious log entries identified for further investigation.

Official documentation:

https://ubuntu.com/server/docs/how-to/observability/install-logwatch/

---

## Exercise 3: Log Management and Rotation with Logrotate

### 🎯 Objective

Configure Logrotate to manage log files, prevent excessive disk usage, and maintain a defined log retention period.

Linux systems continuously generate logs. Without proper management, log files can consume significant storage.

Logrotate helps administrators:

- Rotate log files.
- Compress older logs.
- Retain a specified number of historical files.
- Remove outdated logs.
- Create new log files with appropriate permissions.

### Step 1: Install Logrotate

Run:

```bash
sudo apt update
sudo apt install logrotate -y
```

Verify the installation:

```bash
logrotate --version
```

### Step 2: Understand the Configuration

Logrotate configuration files are generally stored in:

```text
/etc/logrotate.conf
/etc/logrotate.d/
```

The main configuration file contains global settings.

Application-specific configurations are commonly stored inside `/etc/logrotate.d/`.

### Step 3: Create a Test Log File

Create a custom log file:

```bash
sudo touch /var/log/custom_log.log
```

Add sample entries:

```bash
echo "System log rotation test entry" | sudo tee -a /var/log/custom_log.log
```

### Step 4: Create a Logrotate Configuration

Create:

```bash
sudo nano /etc/logrotate.d/custom_logs
```

Add:

```text
/var/log/custom_log.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

### Configuration Explanation

| Directive | Purpose |
|---|---|
| `daily` | Rotate the log daily when logrotate runs. |
| `rotate 7` | Retain up to seven rotated files. |
| `compress` | Compress older rotated logs. |
| `delaycompress` | Delay compression until the next rotation cycle. |
| `missingok` | Do not report an error if the log file is missing. |
| `notifempty` | Do not rotate an empty log file. |
| `create 0640 root adm` | Create a new log file with specified permissions and ownership. |

> [!NOTE]
> The ownership and group must match the requirements of the application writing to the log. The example uses `root:adm`, which is common for Ubuntu system logs.

### Step 5: Test the Configuration

Run a debug test:

```bash
sudo logrotate -d /etc/logrotate.d/custom_logs
```

The `-d` option displays what Logrotate would do without actually rotating the files.

### Step 6: Perform a Controlled Rotation Test

For a disposable test file, force a rotation:

```bash
sudo logrotate -f /etc/logrotate.d/custom_logs
```

Inspect the result:

```bash
ls -lh /var/log/custom_log*
```

You may see a newly created log file and a rotated historical file.

### Step 7: Review the Results

Confirm:

- The configuration is valid.
- The log file is rotated as expected.
- Historical files are retained.
- Compression is applied according to the configuration.
- File permissions and ownership are correct.

**Expected Output:**

- Logrotate installed.
- Custom rotation policy configured.
- Configuration validated.
- Test log rotated successfully.
- Historical log retention demonstrated.

Official resource:

https://github.com/logrotate/logrotate

---

## Exercise 4: Real-Time Log Monitoring with Splunk

### 🎯 Objective

Use Splunk Enterprise to collect, index, search, and monitor Linux system logs.

Splunk is a data analytics and security monitoring platform commonly used for log analysis and SIEM-related activities.

It can help security analysts:

- Search system logs.
- Monitor authentication events.
- Investigate suspicious activities.
- Create dashboards.
- Identify unusual event patterns.
- Correlate events from multiple sources.

### Step 1: Download Splunk Enterprise

Visit the official Splunk download page:

https://www.splunk.com/en_us/download/splunk-enterprise.html

Select the appropriate Linux Debian package.

> [!IMPORTANT]
> Avoid old hardcoded download URLs and outdated package versions. Always download a currently supported release from the official Splunk website and review its system requirements and license terms.

### Step 2: Install Splunk

Navigate to the directory containing the downloaded package.

Example:

```bash
cd ~/Downloads
```

Install the Debian package:

```bash
sudo dpkg -i splunk_package_name.deb
```

Replace the example filename with the actual downloaded package name.

### Step 3: Start Splunk

Run:

```bash
sudo /opt/splunk/bin/splunk start --accept-license
```

Follow the prompts to create the administrator account.

Enable startup at boot:

```bash
sudo /opt/splunk/bin/splunk enable boot-start
```

### Step 4: Access the Splunk Web Interface

Open a browser and navigate to:

```text
http://localhost:8000
```

Log in using the administrator account created during setup.

### Step 5: Add Linux Log Sources

Navigate to:

```text
Settings → Add Data → Monitor
```

Select the appropriate log files.

For example:

```text
/var/log/syslog
/var/log/auth.log
/var/log/kern.log
```

Select the appropriate source type and configure the input.

> [!WARNING]
> Do not automatically ingest every file under `/var/log`. Some files contain sensitive information, duplicate events, or data that is not useful for your assessment. Select only the required log sources and restrict access to the resulting data.

### Step 6: Search Collected Logs

Open the Search & Reporting application.

Use the following SPL searches.

Search recent system events:

```spl
index=* | head 50
```

Search for failed authentication messages:

```spl
index=* "Failed password"
```

Search for successful SSH authentication messages:

```spl
index=* "Accepted password"
```

Search for sudo activity:

```spl
index=* "sudo"
```

These are introductory searches. In a properly configured deployment, use explicit indexes and appropriate time ranges to narrow the results.

### Step 7: Create a Basic Dashboard

Create a dashboard with panels showing:

- Total log events.
- Failed authentication events.
- Successful SSH logins.
- Sudo-related activities.
- System error messages.

Use appropriate time ranges and filters.

**Expected Output:**

- Splunk installed and running.
- Linux log sources configured.
- Log events searchable.
- Authentication activity reviewed.
- Basic monitoring dashboard created.

Official documentation:

https://help.splunk.com/en/splunk-enterprise/get-started/install-and-upgrade

---

## Exercise 5: Log Collection and Visualization with the ELK Stack

### 🎯 Objective

Use the ELK Stack to collect, process, index, search, and visualize Linux system log data.

The ELK Stack consists of:

| Component | Function |
|---|---|
| Elasticsearch | Stores, indexes, and searches log data. |
| Logstash | Collects, processes, and forwards log data. |
| Kibana | Provides a graphical interface for searching and visualizing data. |

The Elastic Stack is widely used for log management, observability, and security analytics.

### Step 1: Understand the Architecture

```mermaid
flowchart LR
    A["Linux System Logs"] --> B["Logstash"]
    B --> C["Elasticsearch"]
    C --> D["Kibana"]
    D --> E["Search and Dashboards"]
```

### Step 2: Install the Elastic Stack

Follow the official Elastic installation documentation:

- Elasticsearch: https://www.elastic.co/docs/deploy-manage/deploy/self-managed/installing-elasticsearch
- Logstash: https://www.elastic.co/docs/reference/logstash/installing-logstash
- Kibana: https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-kibana

For Debian-based systems, Elastic provides signed APT repositories and individual `.deb` packages.

> [!IMPORTANT]
> Install compatible versions of Elasticsearch, Logstash, and Kibana. Keep the components on the same release version. Do not assume Ubuntu's default package repositories contain the latest Elastic packages.

### Step 3: Start Elasticsearch

After installing Elasticsearch:

```bash
sudo systemctl enable --now elasticsearch
```

Check the service:

```bash
sudo systemctl status elasticsearch
```

Verify that Elasticsearch responds locally:

```bash
curl -k https://localhost:9200
```

> [!NOTE]
> Recent Elasticsearch installations enable security by default. You may need the generated credentials or configured authentication details when connecting to the service. Do not disable security simply to make the example work.

### Step 4: Configure Logstash

Create a configuration file:

```bash
sudo nano /etc/logstash/conf.d/syslog.conf
```

Add the following basic pipeline:

```text
input {
  file {
    path => ["/var/log/syslog"]
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/sincedb-syslog"
  }
}

output {
  elasticsearch {
    hosts => ["https://localhost:9200"]
    index => "syslog-%{+YYYY.MM.dd}"
    user => "logstash_internal"
    password => "REPLACE_WITH_SECURE_PASSWORD"
    ssl_certificate_authorities => ["/path/to/http_ca.crt"]
  }
}
```

Replace the example credentials and certificate path with the actual values configured for your Elastic environment.

The `logstash_internal` account should be a properly configured account with only the permissions required for indexing the target data.

### Configuration Explanation

| Setting | Purpose |
|---|---|
| `input` | Defines where Logstash receives data. |
| `file` | Reads log entries from a file. |
| `path` | Specifies the log file location. |
| `start_position` | Controls the initial reading position for a new file input. |
| `sincedb_path` | Tracks the file reading position. |
| `output` | Defines where processed events are sent. |
| `elasticsearch` | Sends events to Elasticsearch. |
| `index` | Defines the destination index name. |
| `user` / `password` | Provides authentication. |
| `ssl_certificate_authorities` | Identifies the trusted certificate authority. |

### Step 5: Validate the Logstash Configuration

Run:

```bash
sudo /usr/share/logstash/bin/logstash --path.settings /etc/logstash -t
```

Review the output for configuration errors.

### Step 6: Start Logstash

Run:

```bash
sudo systemctl enable --now logstash
```

Check its status:

```bash
sudo systemctl status logstash
```

Inspect recent service messages:

```bash
sudo journalctl -u logstash -n 50
```

### Step 7: Install and Start Kibana

Install Kibana using the same Elastic package repository and release version as Elasticsearch.

Start the service:

```bash
sudo systemctl enable --now kibana
```

Check its status:

```bash
sudo systemctl status kibana
```

### Step 8: Access Kibana

Open:

```text
http://localhost:5601
```

Complete any required enrollment or authentication steps.

### Step 9: Create a Data View

In Kibana:

1. Open Stack Management.
2. Navigate to Data Views.
3. Create a new data view.
4. Enter the index pattern:

```text
syslog-*
```

5. Select the appropriate timestamp field if available.
6. Save the data view.

### Step 10: Explore and Visualize Log Data

Open Discover and inspect the indexed log events.

Create dashboard panels for:

- Total log events.
- Events over time.
- Authentication failures.
- System error messages.
- Sudo activity.
- Frequent log sources.

**Expected Output:**

- Elasticsearch running.
- Logstash pipeline configured.
- System log events indexed.
- Kibana data view created.
- Log events searchable.
- Basic visualization dashboard created.

Official documentation:

https://www.elastic.co/docs/products/elastic-stack

---

# 📊 Expected Results and Assessment Output

After completing the five exercises, you should be able to demonstrate the following results.

| Exercise | Tool | Expected Result |
|---|---|---|
| 1 | Rsyslog | Centralized log forwarding demonstrated using two Linux machines. |
| 2 | Logwatch | Daily system log report generated. |
| 3 | Logrotate | Log rotation, compression, and retention tested. |
| 4 | Splunk | Linux logs collected, searched, and visualized. |
| 5 | ELK Stack | Logs processed, indexed, searched, and displayed in Kibana. |

## 🔎 Common Security Events to Investigate

System log analysis helps identify potentially suspicious activities.

| Security Event | Possible Indicator | Investigation |
|---|---|---|
| Repeated failed logins | Multiple authentication failures. | Review source addresses and affected accounts. |
| Unusual successful login | Access at an unexpected time or from an unfamiliar source. | Verify account activity and access authorization. |
| Unexpected sudo usage | Unusual privilege escalation. | Review the account, command, and timestamp. |
| New user creation | Unapproved account changes. | Check account creation records and authorization. |
| Service restart | Unexpected service interruption or restart. | Review service logs and administrator activity. |
| Firewall rule changes | Unexpected network access changes. | Review firewall configuration and audit records. |
| Log file deletion | Missing or unexpectedly modified logs. | Investigate file metadata and audit events. |
| Repeated system errors | Unusual application or system behavior. | Correlate errors with other system events. |

> [!WARNING]
> A single log entry does not necessarily prove malicious activity. Investigate the surrounding events, timestamps, user accounts, source addresses, and system context before classifying an event as a security incident.

## 🧪 Practical Log Analysis Exercises

Once your logging environment is configured, perform these additional investigations using harmless test events.

### 1. Monitor Failed Authentication Attempts

Search the authentication log:

```bash
sudo grep -i "failed" /var/log/auth.log
```

Questions to investigate:

- How many failed attempts were recorded?
- Which account was targeted?
- What source address was recorded?
- Were there successful logins around the same period?

### 2. Investigate Sudo Activity

Search for sudo events:

```bash
sudo grep -i "sudo" /var/log/auth.log
```

Investigate:

- Which user executed the command?
- What command was executed?
- When did it happen?
- Was the activity expected?

### 3. Review System Service Events

Use:

```bash
sudo journalctl -p warning..alert
```

Investigate:

- Which services generated warnings?
- Were there repeated errors?
- Did any service stop unexpectedly?
- Are the events related to system instability?

### 4. Monitor New System Events

Run:

```bash
sudo journalctl -f
```

In another terminal, generate a harmless test message:

```bash
logger -t security-lab "Testing real-time system log monitoring"
```

Observe whether the event appears.

### 5. Compare Events Across Different Log Sources

Compare:

- `/var/log/syslog`
- `/var/log/auth.log`
- `journalctl`
- Splunk search results.
- Kibana Discover results.

The objective is to understand how the same event may be represented across different logging systems.

---

# 📝 System Log Assessment Report Template

Use the following structure to document your assessment.

## 1. Project Information

| Field | Details |
|---|---|
| Project | System Log Assessment |
| Assessment Type | System Log Analysis |
| Operating System | Ubuntu / Linux |
| Log Sources | Syslog, Auth Log, System Journal |
| Tools Used | Rsyslog, Logwatch, Logrotate, Splunk, ELK |
| Assessment Date | [Enter Date] |
| Analyst | [Enter Name] |

## 2. Assessment Summary

| Assessment Area | Tool | Result |
|---|---|---|
| Centralized Logging | Rsyslog | [Result] |
| Daily Log Reporting | Logwatch | [Result] |
| Log Retention | Logrotate | [Result] |
| Real-Time Monitoring | Splunk | [Result] |
| Log Visualization | ELK Stack | [Result] |

## 3. Security Findings

| ID | Event / Finding | Source | Severity | Status |
|---|---|---|---|---|
| LOG-001 | [Finding] | [Log Source] | [Severity] | [Status] |
| LOG-002 | [Finding] | [Log Source] | [Severity] | [Status] |
| LOG-003 | [Finding] | [Log Source] | [Severity] | [Status] |

## 4. Detailed Finding Template

**Finding Title:** [Suspicious Activity]

**Date and Time:** [Event Timestamp]

**Log Source:** [Syslog / Auth Log / Journal]

**Affected System:** [Hostname]

**Description:**  
[Explain the observed activity.]

**Evidence:**  
[Include relevant log entries or screenshots.]

**Potential Impact:**  
[Explain the possible security implications.]

**Recommended Action:**  
[Describe the investigation or remediation.]

**Investigation Status:**  
[Open / Under Investigation / Resolved / False Positive]

## 5. Final Assessment Summary

Summarize:

- Log sources successfully collected.
- Logging tools configured.
- Suspicious activities identified.
- Important findings validated.
- Security improvements recommended.
- Remaining monitoring gaps.

---

# 🛡️ Security Best Practices for Log Management

To improve system log security:

- Centralize logs from important systems.
- Restrict access to log files.
- Protect log transmission using encryption.
- Synchronize system clocks using reliable time sources.
- Configure appropriate log retention policies.
- Monitor failed authentication attempts.
- Review privileged account activities.
- Protect logs against unauthorized modification.
- Monitor log collection failures.
- Avoid storing unnecessary sensitive information.
- Regularly test backup and recovery procedures.
- Alert administrators about critical security events.
- Investigate suspicious events using multiple sources.
- Maintain documented incident response procedures.

## 🔐 Important Log Security Considerations

| Security Control | Why It Matters |
|---|---|
| Access Control | Prevents unauthorized users from reading or modifying logs. |
| Encryption | Protects log data during transmission and storage where supported. |
| Time Synchronization | Helps correlate events across different systems. |
| Log Retention | Preserves historical evidence for investigations. |
| Log Integrity | Helps identify unauthorized changes or deletion. |
| Centralized Storage | Reduces dependence on individual system log files. |
| Monitoring and Alerting | Helps detect suspicious activity promptly. |
| Backup | Supports recovery and investigation after system failure. |

> [!IMPORTANT]
> Centralized logging alone does not guarantee log integrity. Use appropriate access controls, secure transport, restricted administrative privileges, protected backups, and integrity monitoring.

## 🚑 Basic Security Incident Investigation Workflow

When suspicious activity is identified:

1. Record the event timestamp and affected hostname.
2. Identify the relevant log source.
3. Preserve the original log evidence.
4. Identify associated user accounts and source addresses.
5. Review events before and after the suspicious activity.
6. Correlate information from multiple log sources.
7. Determine whether the activity is legitimate or suspicious.
8. Escalate confirmed incidents according to organizational procedures.
9. Apply appropriate containment and remediation.
10. Document the investigation and its outcome.

---

## 🎓 Key Takeaways

By completing this project, you will gain practical experience in:

- Understanding Linux system logs.
- Collecting and forwarding log messages.
- Configuring centralized logging.
- Generating automated log reports.
- Managing log retention and rotation.
- Monitoring authentication events.
- Searching and analyzing system logs.
- Using Splunk for security monitoring.
- Understanding the ELK Stack architecture.
- Building basic log visualization dashboards.
- Identifying suspicious system activities.
- Supporting security incident investigations.

## 📚 References and Learning Resources

| Resource | Description |
|---|---|
| [Rsyslog Documentation](https://docs.rsyslog.com/) | Centralized logging and log forwarding. |
| [Ubuntu Logwatch Guide](https://ubuntu.com/server/docs/how-to/observability/install-logwatch/) | Logwatch installation and configuration. |
| [Logrotate GitHub](https://github.com/logrotate/logrotate) | Log rotation and retention management. |
| [Splunk Documentation](https://help.splunk.com/) | Log collection, searching, and dashboards. |
| [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual) | Search Processing Language (SPL). |
| [Elastic Stack Documentation](https://www.elastic.co/docs/products/elastic-stack) | Elasticsearch, Logstash, and Kibana. |
| [Elasticsearch Documentation](https://www.elastic.co/docs) | Log indexing and searching. |
| [Linux Journal Documentation](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) | Working with systemd journal logs. |
| [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | Application logging security best practices. |

## 🏁 Conclusion

System log analysis is an important part of cybersecurity monitoring, system administration, and incident response.

Through this project, you explored how Linux systems generate logs, how Rsyslog can centralize log collection, how Logwatch summarizes system activities, and how Logrotate manages log retention.

You also gained exposure to Splunk and the ELK Stack, two widely used platforms for collecting, searching, analyzing, and visualizing log data.

By combining these tools, security analysts can investigate suspicious authentication attempts, monitor privileged activities, identify unusual system behavior, and preserve valuable evidence for incident investigations.

**Remember: Logs are more than records of system activity. When collected, protected, and analyzed correctly, they become valuable evidence for understanding and responding to security incidents.**
