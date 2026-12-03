# PsExec — Agentless Remote Execution & Process Control for Windows



**PsExec** is a zero-agent command-line utility for executing processes, interactive shells, and `SYSTEM`-level diagnostics across remote Windows hosts. Unlike traditional remote tools, it requires **no pre-installed client software** on target endpoints—everything operates dynamically over standard encrypted SMB named pipes.

[How It Works](#how-it-works) • [Command Recipes](#command-recipes) • [CLI Flags](#cli-reference) • [Security Contexts](#security-contexts) • [Requirements](#prerequisites)

---

### How It Works

```text
[ Admin Workstation ]                                [ Target Windows Host ]
  PsExec64.exe                                         ADMIN$ (SMB / TCP 445)
       │                                                         │
       ├── 1. Authenticates & copies temporary PSEXESVC.exe ────►│
       ├── 2. Registers & starts transient Windows Service ─────►│
       ├── 3. Establishes encrypted Named Pipes (I/O streams) ◄─►│
       ├── 4. Spawns target process (SYSTEM / Admin / Session) ─►│
       └── 5. Stops service & removes binary upon exit ─────────►│
```

---

### Command Recipes

**1. Interactive remote shell on a domain server**
```powershell
PsExec64.exe \\SRV-PROD-01 cmd.exe
```

**2. Local `NT AUTHORITY\SYSTEM` troubleshooting console**
```powershell
PsExec64.exe -i -s cmd.exe
```

**3. Push & silently install an MSI/EXE across a server list (`hosts.txt`)**
```powershell
PsExec64.exe @hosts.txt -h -c -f "C:\Deploy\agent.exe" /quiet /norestart
```

**4. Run a diagnostic command across all domain machines and capture output locally**
```powershell
PsExec64.exe \\* -h -accepteula powershell.exe -Command "Get-Service Spooler | Select Status"
```

**5. Launch a GUI utility inside active RDP session `2` without blocking**
```powershell
PsExec64.exe \\RDS-HOST -i 2 -d taskmgr.exe
```

---

### Security Contexts

| Flag | Privilege Level | Typical Use Case |
| :--- | :--- | :--- |
| *(default)* | Standard user token | Querying basic remote info without UAC elevation. |
| **`-h`** | Elevated Admin token | Bypassing remote UAC restrictions for installers, services, and registry edits. |
| **`-s`** | `NT AUTHORITY\SYSTEM` | Deep OS repair, accessing protected registry hives (`SAM`/`SECURITY`), testing service permissions. |
| **`-l`** | Limited / Low integrity | Running untrusted binaries or scripts with stripped administrative rights. |

---

### CLI Reference

```text
Usage: PsExec64.exe [\\computer[,comp2[,...]] | @file | \\*] [options] command [arguments]
```

* **`-u <user> -p <pass>`** — Authenticate using explicit domain or local credentials.
* **`-c [-f] [-v]`** — Copy local executable to target (`-f` force overwrite, `-v` copy only if newer).
* **`-d`** — Detached mode: do not wait for the remote process to terminate.
* **`-i [session]`** — Interact with the console or active RDP session desktop.
* **`-w <dir>`** — Set working directory on the remote host.
* **`-n <sec>`** — Specify connection timeout in seconds.
* **`-r <service>`** — Custom remote service name instead of default `PSEXESVC`.
* **`-accepteula`** — Suppress EULA prompt in automated scripts and CI/CD pipelines.

---

### Prerequisites & Troubleshooting

1. **Network Ports:** `TCP 445` (SMB) must be reachable between admin host and target.
2. **Admin Shares:** `ADMIN$` must be enabled on the target (`HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters\AutoShareWks`).
3. **Workgroup Hosts:** On non-domain machines, set `LocalAccountTokenFilterPolicy = 1` to allow remote administrative tokens.

---

> **Keywords:** `PsExec` • `PsExec64` • `Agentless Remote Execution` • `Windows Remote Shell` • `Run as SYSTEM` • `SMB Named Pipes` • `Windows Server CLI` • `Active Directory Administration` • `Sysinternals PsTools`
