# Splunk Server (Container) & Windows Universal Forwarder (Sysmon) — Setup Guide

---

## Overview

These notes document a working process to:

1. Prepare a container host for Splunk (Ubuntu-based container).
2. Install Splunk Enterprise inside the container.
3. Configure Splunk to receive data from a Windows Universal Forwarder (port example: 9997).
4. Configure a Universal Forwarder to deliver Microsoft-Windows-Sysmon/Operational events (Sysmon) into a dedicated index.

> **Note:** Confirm supported Ubuntu versions and production resource guidance in the official Splunk documentation before production rollout.

---

## Minimum hardware / platform guidance

* **OS:** Ubuntu 22.04 recommended (20.04 / 24.04 may be supported; verify Splunk docs).
* **Memory:** 8 GB+ for evaluation; production requires more.
* **CPU:** 2+ cores (4 cores recommended for comfortable use).

---

## Host configuration (Proxmox example)

If running the container under Proxmox LXC, enable keyctl and nesting for the container from host shell (replace `100` with your container ID):

```bash
pct set 100 --features keyctl=1,nesting=1
```

This allows systemd-like behavior and kernel key handling required by some packages.

---

## Container — initial package setup

Run the following in the container to update and install prerequisites:

```bash
apt update && apt upgrade -y
apt install -y wget curl ca-certificates gnupg lsb-release policykit-1
```

These packages make it safe to download Splunk and handle certificates and package management.

---

## Install Splunk Enterprise (example version 9.3.0)

Download and install the Debian package (update URL/version as needed):

```bash
wget -O splunk-9.3.0.deb "https://download.splunk.com/products/splunk/releases/9.3.0/linux/splunk-9.3.0-51ccf43db5bd-linux-2.6-amd64.deb"
dpkg -i splunk-9.3.0.deb
```

Start Splunk, accept the license, set an initial admin password and enable boot-start:

```bash
/opt/splunk/bin/splunk start --accept-license --answer-yes --no-prompt --seed-passwd 'SetPassword'
/opt/splunk/bin/splunk enable boot-start
service splunk start
service splunk status
```

**Notes:**

* Replace `'SetPassword'` with a secure password and rotate after first login.
* If you installed a different version, adjust the filename/URL accordingly.

---

## Open Splunk to receive data (GUI)

1. Login to Splunk Web (default `https://<splunk-host>:8000`) as `admin`.
2. Navigate: **Settings → Forwarding and receiving → Receive Data**.
3. Click **Add new** in Configure Receiving and configure a listening port (example: `9997`).
4. Save.

**Firewall:** ensure the container/host firewall allows inbound port `9997` from your forwarders.

---

## Install Splunk Universal Forwarder (version 9.3.0)

Follow these steps to install and configure the Universal Forwarder on a Windows system:

1. **Download the installer**

   * Go to the official Splunk download site and obtain the Universal Forwarder for Windows, version 9.3.0 (matching your OS architecture).

2. **Run the installer**

   * Launch the installer and accept the license agreement.
   * Select the option for an *on-premises Splunk Enterprise instance*.

3. **Set admin credentials**

   * Create credentials for the Universal Forwarder admin account (note: this is separate from the Splunk Enterprise admin account).

4. **Configure deployment server**

   * Enter the IP address of your Splunk Enterprise server and specify port `8089`.

5. **Configure receiving indexer**

   * Enter the IP address of the Splunk server and the receiving port you configured earlier (for example, `9997`).

6. **Finish installation**

   * Complete the setup wizard. The Universal Forwarder will install as a Windows service and begin running automatically.

At this point, the Universal Forwarder is installed and configured to send data to the Splunk Enterprise server.

---

## Configure Windows Universal Forwarder to send Sysmon events

Create a local app to keep configuration manageable (example path on the forwarder machine):

```
C:\Program Files\SplunkUniversalForwarder\etc\apps\TA-sysmon-local\local\inputs.conf
```

Place this content in `inputs.conf` (change `index` to your target index):

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = false
renderXml = false
checkpointInterval = 5
current_only = 0
start_from = oldest
index = sysmon_index          ; <-- change to your target index
sourcetype = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational
```

**Explanation of important fields:**

* `start_from = oldest` allows historic events to be collected (adjust if unnecessary).
* `index` must exist on the Splunk server or be created via Settings → Indexes.

---

## Install Splunk Sysmon Add-on (TA)

1. Download the Sysmon TA from Splunkbase (example: `TA-for-Sysmon`).
2. Login to Splunk Web on the indexer/instance: **Apps → Manage Apps → Install app from file**.
3. Upload the TA zip and follow prompts.
4. Restart Splunk to load the add-on: `systemctl restart splunk` (or `service splunk restart`).

The TA provides field extractions, macros and knowledge to interpret Sysmon XML events.

---

## Common issue: Access to Sysmon Operational channel (permissions)

If the forwarder service account cannot read `Microsoft-Windows-Sysmon/Operational`, grant read access using `wevtutil`.

Open an elevated (Admin) command prompt on the Windows host and run:

```cmd
wevtutil sl Microsoft-Windows-Sysmon/Operational /ca:"O:BAG:SYD:(A;;0x1;;;SY)(A;;0x1;;;BA)(A;;0x1;;;AU)"
```

This sets a channel access descriptor that allows appropriate accounts to read the channel. Use with care — verify organizational security policy.

---

## Check the SplunkForwarder service account

In PowerShell, verify what account the SplunkForwarder service is running as:

```powershell
Get-WmiObject Win32_Service | Where-Object { $_.Name -eq "SplunkForwarder" } | Select-Object StartName
```

If the service runs as a domain or local user that lacks rights to read the Sysmon channel, you can switch it to `LocalSystem` (if acceptable under your security policy):

```cmd
sc config SplunkForwarder obj= "LocalSystem" password= ""
net stop SplunkForwarder
net start SplunkForwarder
```

**Security note:** Running as `LocalSystem` gives the forwarder broad privileges. Prefer granting specific read permissions to a least-privileged service account when possible.

---

## Verification & troubleshooting

* On Splunk Web, search the `sysmon_index` for recent events: `index=sysmon_index sourcetype=XmlWinEventLog:Microsoft-Windows-Sysmon/Operational | head 10`.
* Check forwarder logs on Windows: `C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log`.
* Check listener on the Splunk side: confirm `splunkd` is listening on 9997 and firewall rules allow traffic.


