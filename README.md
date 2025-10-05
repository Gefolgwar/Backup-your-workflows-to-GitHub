# 💾 N8N Automation: Automated Workflow & Credential Backup to GitHub

## 🚀 Project Overview

This repository hosts a vital n8n workflow designed for **automated version control** and **disaster recovery** of your n8n instance.

The workflow, named **"Backup your credentials to GitHub"** (though it typically handles both workflows and credentials), runs on a schedule to safely export your automation logic and configurations, and commits them to a designated private GitHub repository. This ensures you **never lose your work** and can easily track changes or restore your system after a failure.

---

## ✨ Key Features

* **Automated Scheduling:** Designed to run on a regular schedule (e.g., daily or weekly) to ensure up-to-date backups.
* **Version Control:** Commits exported configuration files (`.json`) to GitHub, enabling you to use Git to track every change and roll back to previous versions.
* **Comprehensive Export:** Uses n8n CLI commands or API calls to export all active **Workflows** and **Credentials** (in encrypted format).
* **Disaster Recovery:** The resulting JSON files can be quickly imported into any new n8n instance for fast system restoration.

---

## 🛠️ Setup and Configuration

### 1. Prerequisites

* A self-hosted **n8n instance** (version 1.x or later recommended).
* A **private GitHub repository** dedicated to storing these backups.

### 2. Importing the Workflow

1.  Download the `Backup your workflows to GitHub.json` file from this repository.
2.  In your n8n interface, navigate to **Workflows** and use the **Import from JSON** option.

### 3. Configuring Global Parameters

The workflow uses specific nodes (like `Globals` or `Set`) to define parameters. You **must** update these values to match your setup:

| Parameter | Example Value | Description |
| :--- | :--- | :--- |
| `repo_owner` | `your-github-username` | Your GitHub username or organization name. |
| `repo_name` | `n8n-backups-repo` | The name of your dedicated private GitHub repository. |
| `path` | `daily_backups/` | The folder path within the repository where files will be saved. |

### 4. Configuring Credentials ⚠️

The n8n instance needs permissions to push files to your repository.

| Node | Credential Type | Purpose |
| :--- | :--- | :--- |
| **GitHub Nodes** | GitHub API | Personal Access Token (PAT) with **`repo` scope** to grant read/write access to the backup repository. |

---

## 🛑 Security and Troubleshooting

**GitHub Security Block ("Secret detected in content"):**

This error occurs when GitHub's scanner finds sensitive data within the file you are trying to commit. This often happens if the workflow is set to export **decrypted** credentials.

**To Fix This:**

1.  **Prioritize Encryption:** Ensure the n8n command or API call used to export credentials exports them in their **encrypted** state.
2.  **Maintain Encryption Key:** Keep your n8n encryption key (`N8N_ENCRYPTION_KEY`) in a secure location (e.g., a vault) separate from GitHub. You will need this key to decrypt and restore credentials later.
3.  **Alternative:** For maximum security, modify the workflow to **only export Workflows** and manually re-enter Credentials upon restoration.
