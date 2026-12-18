
<h1 align="center">Veeam</h1>

<p align="center">
  <b>Backup and recovery for virtual, physical, and cloud workloads.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Veeam-00B336?style=flat-square&logo=veeam&logoColor=white" alt="Veeam" />
  <img src="https://img.shields.io/badge/Hyper--V-0078D6?style=flat-square&logo=hyper-v&logoColor=white" alt="Hyper-V" />
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware" />
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Cloud-4285F4?style=flat-square&logo=cloud&logoColor=white" alt="Cloud" />
</p>

---

## 🚀 Overview

Veeam delivers **backup, restore, and replication** for virtual, physical, and cloud environments.  
The portfolio includes two key products:

| Product | Best for |
|---|---|
| **Veeam Agent** | Backing up individual Windows/Linux servers or workstations |
| **Veeam Backup & Replication** | Centralized backup for the entire IT infrastructure (VMs, physical, cloud) |

---

## 🛠️ Features

| | Feature | Benefit |
|---|---|---|
| 💽 | **Image‑level backups** | Full system recovery, not just files |
| 🖥️ | **Virtual machine backup** | Native support for Hyper‑V and VMware |
| ☁️ | **Cloud‑ready** | Back up to Azure, AWS, or any S3‑compatible storage |
| 🔁 | **Replication** | Real‑time copy for disaster recovery |
| 🗓️ | **Scheduling & retention** | Automated backups with granular retention policies |
| 🔄 | **Instant restore** | Run a VM directly from the backup file |
| 📦 | **File‑level restore** | Recover individual files without full VM restore |
| 🔐 | **Encryption** | Secure backups with AES‑256 |
| 📧 | **Email reports** | Get notified on every backup job |

---

## 🖥️ Veeam Agent

<sub>Backup and restore for physical servers and workstations.</sub>

| Feature | Description |
|---|---|
| **Free for one host** | Single‑host license at no cost |
| **Windows & Linux** | Support for both operating systems |
| **Full‑image or file‑level** | Choose between entire system or specific folders |
| **Flexible destinations** | Local disk, external drive, network share, or Veeam repository |
| **Bare‑metal recovery** | Restore to original or new hardware |

---

## 🏢 Veeam Backup & Replication

<sub>Centralized backup and disaster recovery for the whole environment.</sub>

| Feature | Description |
|---|---|
| **Virtual machine backup** | Hyper‑V and VMware without agents |
| **Physical server backup** | Integrates with Veeam Agents |
| **Cloud backup** | Backup to or from Azure, AWS, Google Cloud |
| **Replication** | DR copy on a secondary site |
| **Instant VM recovery** | Boot a VM directly from a backup |
| **SureBackup** | Automatically verify every backup for recoverability |
| **Scale‑out repositories** | Store backups across different storage tiers |

---

## 📋 Requirements

| Product | Requirements |
|---|---|
| **Veeam Agent** | Windows 7+ / Server 2008 R2+ · Linux (modern distros) · 1 GB RAM · 2 GB disk |
| **Veeam Backup & Replication** | Windows Server 2016+ · 8 GB RAM minimum · 50 GB free disk · x64 CPU |

---

## 📥 Installation

### Veeam Agent

1. Download from the [official website](https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases) or [Linux version](https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases).
2. Run the installer and select **Free** or **Workstation/Server** mode.
3. Configure the backup job and choose a destination.
4. Start the first backup manually or on a schedule.

### Veeam Backup & Replication

1. Download the installer from [veeam.com](https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases).
2. Install the server on a Windows machine with adequate resources.
3. Add your virtual infrastructure (Hyper‑V/VMware) or install agents.
4. Create backup jobs and define retention policies.

---

## ⚡ Quick Start

### Veeam Agent (Windows)

1. Launch **Veeam Agent**.
2. Click **Backup Job** → **New**.
3. Choose what to back up: **Entire computer** or **Volume level**.
4. Select a destination (external drive, NAS, or Veeam repository).
5. Set a schedule and retention.
6. Click **Start Backup**.

### Veeam Backup & Replication

1. Open **Veeam Backup & Replication Console**.
2. Click **Backup Job** → **Virtual Machine**.
3. Select the VMs to protect.
4. Choose a backup repository.
5. Configure schedule, retention, and notifications.
6. Run the job or wait for the schedule.

---

## ⌨️ Command Line & PowerShell

Veeam provides PowerShell modules for automation:

```powershell
# List all backup jobs
Get-VBRJob

# Start a backup job
Start-VBRJob -Job "Daily Backup"

# Restore files from a backup
Restore-VBRFileSystemItem -Backup $backup -Item "C:\Folder\file.txt"
```

> Full documentation: [Veeam PowerShell Reference](https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases)

---

## 📚 Resources

<p align="center">
  <a href="https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases">
    <img src="https://img.shields.io/badge/🌐_Official_Website-00B336?style=for-the-badge&logo=veeam&logoColor=white" alt="Website" />
  </a>
  <a href="https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases">
    <img src="https://img.shields.io/badge/📘_Documentation-4285F4?style=for-the-badge&logo=book&logoColor=white" alt="Documentation" />
  </a>
  <a href="https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases">
    <img src="https://img.shields.io/badge/⬇_Download-FF6B00?style=for-the-badge&logo=download&logoColor=white" alt="Download" />
  </a>
</p>

---

## 📄 License

| Product | Licensing |
|---|---|
| **Veeam Agent** | Free for one host, paid for multiple (Workstation/Server) |
| **Veeam Backup & Replication** | Paid per instance/socket, with trial available |

---

<p align="center">
  <b>One platform to back up everything — virtual, physical, and cloud!</b>
</p>
