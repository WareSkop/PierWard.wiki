# Git Sync & `age` Secrets Guide (Beginner-Friendly)

PierWard uses **Git** for version history and **`age` encryption** so you can back up your entire PierWard configuration safely to a private (or even team-shared) Git repository **without ever storing plaintext passwords in Git**.

---

## 1. What Gets Saved in Git (and What Is NEVER Saved in Git)

| Item | Saved in Git? | Encrypted with `age`? | Notes |
| :--- | :--- | :--- | :--- |
| **`compose.yaml`** & **`compose.pierward.yaml`** | **Yes** | No (plaintext YAML) | Full version history & diffs per commit |
| **Stack `.env` files** | **Yes** | **Yes** (`.env.age`) | Encrypted before hitting Git; plaintext `.env` is never committed |
| **Backup Target Credentials** (Restic/SFTP/REST passwords) | **Yes** | **Yes** (`backup-targets/*.yaml.age`) | Safe to store in Git |
| **OCI Registry Credentials** | **Yes** | **Yes** (`.yaml.age`) | Safe to store in Git |
| **Networks, IPAM Allocations & Agent Metadata** | **Yes** | No | Allows full topology recovery |
| **Your `age` Private Key (`AGE-SECRET-KEY-...`)** | **NEVER** | — | **You must back this up yourself** (e.g. password manager) |
| **Container Runtime Data / Volumes** | **NEVER** | — | Backed up via the **[Backups](Backups-and-Restore-Guide)** tab |

---

## 2. Step 1: Generate Your `age` Encryption Key

Open **Settings → Git & Secrets** in PierWard. It is organized into three sub-tabs: **Git Sync & History**, **age Encryption**, and **Disaster Recovery**.

![Git and Secrets View](images/07-git-and-secrets.png)

1. Switch to the **age Encryption** sub-tab and click **Generate New age Keypair**.
2. PierWard displays your **Public Key** (`age1...`) and **Private Key** (`AGE-SECRET-KEY-1...`).
3. **CRITICAL:** Copy the `AGE-SECRET-KEY-1...` string into your password manager (1Password, Bitwarden, KeePass, etc.) right away.
   - PierWard uses the **Public Key** to encrypt secrets.
   - Only the **Private Key** can decrypt them during a disaster recovery on a new Hub.

> **Why do I need an `age` key before adding secrets?**
> PierWard refuses to store plaintext secrets in Git or SQLite without an `age` public key. Generating the key first ensures all `.env` files, Restic passwords, and Registry tokens are encrypted from day one.

---

## 3. Step 2: How to Add Secrets to a Stack

You do **not** need to run `age` commands by hand:
1. Go to **Stacks**, select a stack, and open the **Configuration** sub-tab.
2. Put your sensitive values (database passwords, API tokens) in the **`.env`** editor, e.g.:
   ```env
   DB_PASSWORD=my-super-secret-password
   API_TOKEN=tok_123456
   ```
3. Reference them in `compose.yaml` as `${DB_PASSWORD}` and `${API_TOKEN}`.
4. When you save or deploy the stack, PierWard:
   - Encrypts `.env` with your `age` public key and commits `.env.age` to Git.
   - Sends the decrypted `.env` directly to the Agent over `wss://` with strict `0600` file permissions.

---

## 4. Step 3: Connect a Git Repository (Auto-Push)

On the **Git Sync & History** sub-tab under **Git Repository & Auto-Sync**:
1. **Remote URL:** Enter your Git repo URL (e.g. `https://github.com/yourname/pierward-gitops.git` or `git@github.com:yourname/pierward-gitops.git`).
2. **Branch:** Usually `main`.
3. **Authentication:**
   - **HTTPS PAT:** Enter your username and a Personal Access Token with `repo` write access.
   - **SSH Key:** Paste a dedicated deploy SSH private key.
4. Enable **Auto-Push on every change** and click **Save Git Config**.
5. Click **Sync Now** to push your initial state, then check **Commit History & Diffs** below to inspect every commit or roll back a stack to an earlier commit.

---

## 5. Step 4: 1-Key Disaster Recovery (Restoring on a New Hub)

If your Hub server dies completely:
1. Install PierWard Hub on a new server and create the admin account.
2. Open **Settings → Git & Secrets** → **Disaster Recovery**.
3. Enter your **Git Remote URL**, **Authentication** (PAT or SSH key), and your saved **`AGE-SECRET-KEY-1...`**.
4. Click **Recover from Git**.
   - PierWard clones the repository, decrypts all `.env.age` files, backup target credentials, and registry tokens, and restores all stacks, networks, and agent records in one step.
