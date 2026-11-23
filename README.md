# Windows Helpdesk Administration Toolkit

## Overview
This repository contains a collection of PowerShell automation scripts designed to streamline common IT helpdesk tasks. The goal of this toolkit is to reduce manual repetition during workstation setups and standard troubleshooting procedures.

## Repository Structure
* **onboarding/**: Scripts for provisioning new user workstations.
* **maintenance/**: Scripts for system troubleshooting and network repair.

## Included Scripts

### 1. Automated Software Installer
* **Location:** `onboarding/install_apps.ps1`
* **Description:** Uses the Windows Package Manager (winget) to silently install standard business applications (Google Chrome, Zoom, Adobe Reader).
* **Impact:** Reduces software provisioning time by approximately 15 minutes per workstation.

### 2. Network Connectivity Fixer
* **Location:** `maintenance/fix_network.ps1`
* **Description:** Automates the standard network troubleshooting workflow. It releases the current IP address, flushes the local DNS (Domain Name System) cache, and renews the IP address.
* **Impact:** Resolves common "No Internet" or "Page Cannot Be Displayed" tickets with a single click.
* **Note:** Releasing the IP address briefly drops the network connection, including any remote-support session. Run it locally or warn the user first.

### 3. Service Desk Master Console
* **Location:** `master_tool.ps1`
* **Description:** An interactive command-line menu that unifies the toolkit.
* **Key Features:**
    * **Audit Logging:** Writes a timestamped log of every action to `C:\Temp\Helpdesk_Tool_Log.txt` for accountability.
    * **Safety Checks:** Detects whether the script is running with Administrator privileges and warns the user if it is not.
    * **System Reporting:** Queries WMI/CIM (Windows Management Instrumentation / Common Information Model) to retrieve hardware serial numbers and OS versions.

## How to Run
**Note:** By default, Windows restricts the execution of local scripts.

1. Open PowerShell as Administrator.
2. Allow local scripts for your user only (no machine-wide change):
   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
   ```
   If the files were downloaded as a ZIP, unblock them first: `Get-ChildItem -Recurse | Unblock-File`
3. Navigate to the directory and run a script:
   ```powershell
   .\maintenance\fix_network.ps1
   .\master_tool.ps1
   ```

---
Carl Weitzel · IT Support Engineer | Identity & Access • Networking • Security · [weitdev.com](https://weitdev.com)
