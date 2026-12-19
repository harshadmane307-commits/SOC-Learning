#  Day 02 – Lab: Simulating and Detecting Windows PowerShell Events



## 📌 Lab Overview

Today's lab focuses on simulating and detecting Windows PowerShell activities using Windows Event Viewer.

PowerShell is a powerful command-line shell and scripting language used by administrators to automate tasks and manage Windows systems.

However, attackers can also abuse PowerShell to execute malicious commands, download payloads, perform reconnaissance, and carry out other suspicious activities.

As a SOC Analyst, monitoring PowerShell activity is important for identifying potentially malicious behavior.

## Lab Objectives

- Understand Windows PowerShell logging.
- Generate normal PowerShell activities.
- Enable PowerShell Script Block Logging.
- Understand Windows Event Viewer.
- Identify PowerShell-related event IDs.
- Investigate suspicious PowerShell execution.
- Understand how SOC analysts monitor Windows endpoints.

## 🧰 Tools and Technologies Used

- Windows 10 / Windows 11
- Windows PowerShell
- Windows Event Viewer
- Windows Security Logs
- PowerShell Operational Logs

## 1. Introduction to Windows PowerShell

Windows PowerShell is a command-line shell and scripting environment used to manage and automate Windows operating systems.

### Why Do SOC Analysts Monitor PowerShell?

PowerShell monitoring helps identify:

- Suspicious command execution.
- Unauthorized script execution.
- Encoded PowerShell commands.
- Unusual process creation.
- Suspicious system reconnaissance.
- Potential malicious script activity.

## 2. Enable PowerShell Logging

To monitor PowerShell activities, enable Script Block Logging.

### Steps:

1. Press `Win + R`.
2. Type `gpedit.msc`.
3. Navigate to:

```text
Computer Configuration
    → Administrative Templates
        → Windows Components
            → Windows PowerShell
```

4. Find **Turn on PowerShell Script Block Logging**.
5. Open the policy.
6. Select **Enabled**.
7. Click Apply and OK.

This enables PowerShell script block logging.

> Note: Group Policy Editor may not be available on some Windows editions. Administrative permissions may also be required.

## 3. Simulating an Encoded PowerShell Command

Attackers sometimes use encoded PowerShell commands to make command-line activity less readable.

For this lab, we will generate and execute an encoded harmless command.

### Step 1: Generate an Encoded Command

```powershell
$command = "Write-Output 'SOC Lab Test'"

$bytes = [System.Text.Encoding]::Unicode.GetBytes($command)

$encoded = [Convert]::ToBase64String($bytes)

$encoded
```

### Step 2: Execute the Encoded Command

```powershell
powershell.exe -EncodedCommand <PASTE_ENCODED_VALUE_HERE>
```

This executes a harmless command that prints:

```text
SOC Lab Test
```

### SOC Analyst Observation

Encoded PowerShell commands are not automatically malicious.

However, their presence can be suspicious, especially when combined with unusual parent processes, unexpected network connections, or other indicators of compromise.

## 4. Detecting PowerShell Events Using Event Viewer

Windows Event Viewer helps analysts investigate system and security-related activities.

### Steps to Open Event Viewer

1. Press `Win + R`.
2. Type `eventvwr.msc`.
3. Press Enter.
4. Navigate to:

```text
Applications and Services Logs
    → Microsoft
        → Windows
            → PowerShell
                → Operational
```

5. Look for PowerShell-related events.

### Important PowerShell Event IDs

**Event ID 400 – PowerShell Engine Started**

Indicates that a PowerShell engine has started.

**Event ID 403 – PowerShell Engine Stopped**

Indicates that a PowerShell engine has stopped.

**Event ID 4103 – Module Logging**

Records details about PowerShell module activity when module logging is enabled.

**Event ID 4104 – Script Block Logging**

Records PowerShell script block content when Script Block Logging is enabled.

### Important Windows Security Event ID

**Event ID 4688 – Process Creation**

Records when a new process is created, provided the relevant audit policy is enabled.

This event can help SOC analysts investigate PowerShell process execution.

> Note: Event availability depends on the logging and auditing policies configured on the system.

## 5. Investigating PowerShell Logs Using PowerShell

You can also investigate Windows PowerShell logs directly using PowerShell commands.

### Search for Event ID 4104

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 20
```

### Search for PowerShell Engine Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 400,403
} -MaxEvents 20
```

### Search for Process Creation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 20
```

These commands retrieve recent events from the respective Windows event logs.

## 6. SOC Analyst Investigation

During PowerShell log investigation, a SOC Analyst should look for:

- Unusual PowerShell execution.
- Encoded command usage.
- Suspicious parent-child process relationships.
- Unexpected PowerShell execution by standard users.
- Commands involving unusual network activity.
- Suspicious script execution.
- Repeated PowerShell process creation.

### Investigation Questions

1. Which user executed PowerShell?
2. When was the PowerShell process started?
3. What command was executed?
4. Was an encoded command used?
5. Which process launched PowerShell?
6. Was there any suspicious network activity?
7. Is the activity expected or unusual for that user?

## 7. Key Learnings

Today, I learned:

- [x] Introduction to Windows PowerShell.
- [x] Importance of PowerShell monitoring in SOC operations.
- [x] How to generate normal PowerShell activity.
- [x] How to enable Script Block Logging.
- [x] How to use Windows Event Viewer.
- [x] Importance of Event ID 4104.
- [x] Introduction to Event IDs 400, 403, 4103, and 4688.
- [x] How to investigate PowerShell logs.
- [x] How encoded PowerShell commands work.

## 8. Practical Tasks

- [ ] Enable PowerShell Script Block Logging.
- [ ] Execute basic PowerShell commands.
- [ ] Generate an encoded harmless PowerShell command.
- [ ] Open Windows Event Viewer.
- [ ] Locate PowerShell Operational Logs.
- [ ] Identify Event ID 4104.
- [ ] Investigate PowerShell engine events.
- [ ] Explore Windows Security Event ID 4688.
- [ ] Document observations and findings.

## 9. Conclusion

In this lab, I explored how Windows PowerShell activities can be simulated and monitored using Windows Event Viewer.

I learned how PowerShell logging helps SOC Analysts understand command execution and investigate potentially suspicious activities.

I also explored important Windows Event IDs, especially Event ID 4104, which helps analysts review PowerShell script block activity.

This practical exercise helped me understand the importance of Windows endpoint monitoring and log investigation in a SOC environment.

---

## 📚 Learning Progress

- **Day 01:** Introduction to Log Analysis – ✅ Completed
- **Day 02:** Simulating and Detecting Windows PowerShell Events – ✅ Completed

---

**Learning Track:** SOC Analyst

**Day:** 02

**Lab:** Simulating and Detecting Windows PowerShell Events

**Tools:** Windows PowerShell | Event Viewer | Windows Event Logs

**Focus:** Windows Security Monitoring | PowerShell Logging | Threat Detection
