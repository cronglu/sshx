# SSH Manager (`sshx`) - Pure Go TUI & CLI Edition

A modern, blazing-fast, single-binary SSH and Port Forwarding manager written in pure Go.

Built to completely replace `sshpass`, eliminating the hassle of manually typing passwords, IPs, ports, and jump host parameters. Delivers Tabby/K9s-level host and tunnel orchestration directly in your terminal.

---

## ✨ Key Features

- **Zero `sshpass` & Zero Secret Leakage**:
  - Pure Go PTY terminal session takeover (`golang.org/x/crypto/ssh` + `golang.org/x/term` in raw mode).
  - Passwords and keys are negotiated purely in memory. No temporary askpass shell scripts in `/tmp` and no secrets visible in process argument lists.
- **Dual-Mode Interaction**:
  - **Multi-Panel TUI (Bubbletea + Lipgloss)**: Lazygit/K9s-style interactive dashboard with grouped host trees, live search filter (`/`), jump chain visualization, active tunnel monitors, and modal forms for adding/editing servers.
  - **Blazing Fast CLI & FZF**: Instant connect via `sshx <alias>` or fuzzy picker `sshx fzf`.
- **All-Round Port Forwarding & Tunnels (`-L`, `-R`, `-D`)**:
  - **`-L` (Local Port Forwarding)**: Map remote internal services (e.g. VNC `5900`, NewAPI `3000`) to local ports.
  - **`-D` (Dynamic SOCKS5 Proxy)**: Built-in RFC 1928 SOCKS5 proxy server (e.g. `127.0.0.1:1080`) for full intranet subnet roaming (such as `192.168.0.0/16`).
  - **`-R` (Remote Port Forwarding)**: Reverse tunnels.
  - Run tunnels concurrently with interactive SSH shells, or run standalone in the background/foreground.
- **Arbitrary Multi-Hop Bastion (Jump Host) Support**:
  - RFC 4254 `direct-tcpip` recursive channel chaining (`Local ➔ Bastion 1 ➔ Bastion 2 ➔ Target`).
- **One-Click Public Key Deployment (`ssh-copy-id`)**:
  - Press `c` in TUI or run `sshx copy-id <alias>` to automatically deploy your local `~/.ssh/id_*.pub` to the remote server's `~/.ssh/authorized_keys`, upgrading password-based hosts to passwordless key auth.
- **Standalone Configuration**:
  - Dedicated configuration file at `~/.ssh/sshx.json`. Does not modify or pollute your system `~/.ssh/config`.
  - Automatically migrates existing entries from legacy `~/.ssh/ssh-manager.json` or `~/.server_manager.json`.
- **Cloud Backup with GitHub Secret Gist**:
  - Backup and restore configurations across machines via GitHub PAT.
  - Supports client-side **AES-256-GCM** encryption with a Master Password before uploading to the cloud.

---

## 🚀 Installation & Build

Requires Go 1.20+:

```bash
# Clone the repository
git clone git@github.com:cronglu/sshx.git
cd sshx

# Build single binary
go build -o sshx .

# Optional: install to your PATH
sudo cp sshx /usr/local/bin/
```

---

## 📖 Usage

### 1. Multi-Panel TUI Mode
Simply run without arguments:
```bash
sshx
```

#### TUI Keyboard Shortcuts:
| Key | Action |
| :--- | :--- |
| `↑` / `k`, `↓` / `j` | Navigate server list |
| `Enter` | Connect to interactive SSH shell (auto-starts configured tunnels) |
| `t` | Run tunnels only (background/foreground daemon mode) |
| `c` (or `Shift+K`) | One-click copy local public key (`ssh-copy-id`) |
| `p` | Probe connection latency, auth method, and server fingerprint |
| `a` | Add new server (modal form) |
| `e` | Edit selected server |
| `d` | Delete selected server |
| `T` | Add port forwarding / tunnel rule to selected server |
| `s` | Backup / restore configuration to GitHub Secret Gist |
| `/` | Instant fuzzy search filter |
| `q` / `Esc` | Quit / Close modal |

---

### 2. Fast CLI & FZF Mode

#### A. 别名极速直连（已保存的主机 - 彻底告别输 IP 和密码）
```bash
# 敲别名直连终端（若唯一匹配直接连，模糊多项则进入 fzf）
sshx bastion
sshx web-01

# 快捷探测主机延迟与鉴权方式
sshx test bastion
sshx test web-01

# 快捷免密执行远端命令
sshx exec bastion "hostname && uname -a"

# 快捷在当前前台/后台开启隧道 (-L, -R, -D)
sshx tunnel bastion

# 一键免密推送公钥
sshx copy-id bastion
```

#### B. 临时主机直连（1:1 平替 sshpass，甚至更省事）
```bash
# 1. 替代 sshpass 显式传密方式（连 ssh 三个字母都不用打）
# 等价于: sshpass -p 'YourPassword' ssh admin@192.168.1.20
sshx -p 'YourPassword' admin@192.168.1.20
sshx -pYourPassword admin@192.168.1.20

# 2. 连密码都不想输：自动尝试内置常用密码与 ~/.ssh/ 默认公钥
sshx admin@192.168.1.20
sshx admin@192.168.1.10

# 3. 临时机器直接带跳板机
sshx -J bastion -p 'YourPassword' deploy@192.168.10.50

# 4. 临时机器直接执行命令
sshx -p 'YourPassword' admin@192.168.1.20 "hostname"
```

#### C. 管理与云同步
```bash
# 列出所有主机
sshx list

# 交互式 fzf 模糊选择
sshx fzf

# 配置备份与恢复 (GitHub Secret Gist)
sshx sync push
sshx sync pull
```

---

## 🛠 Configuration Schema (`~/.ssh/sshx.json`)

```json
{
  "version": 1,
  "settings": {
    "defaultPrivateKey": "~/.ssh/id_ed25519"
  },
  "servers": {
    "bastion": {
      "name": "bastion",
      "group": "production",
      "host": "192.168.1.10",
      "port": 22,
      "user": "admin",
      "authMethod": "auto",
      "password": "YourPassword",
      "useCommonPasswords": true,
      "tunnels": [
        {
          "type": "local",
          "local": "127.0.0.1:5900",
          "remote": "192.168.10.50:5900",
          "description": "VNC Desktop"
        },
        {
          "type": "dynamic",
          "local": "127.0.0.1:1080",
          "description": "SOCKS5 Proxy for 192.168.0.0/16"
        }
      ]
    },
    "web-01": {
      "name": "web-01",
      "group": "production",
      "host": "192.168.1.20",
      "port": 22,
      "user": "deploy",
      "authMethod": "auto",
      "privateKeyPath": "~/.ssh/id_ed25519"
    }
  }
}
```

---

## 🗺️ Roadmap & 待办优化

关于未来演进方向与架构设计详情，请参阅 [TODO.md](file:///Users/crl/www/self-www/ai/sshx/TODO.md)。

- [ ] **并发连接池 (Concurrent SSH Connection Pool & Multiplexing)**：对标 OpenSSH `ControlMaster/ControlPersist`，多会话/通道复用单条底层连接，空闲保活与自动重连，大幅降低跨跳板机与频繁 CLI 调用的握手开销（目标响应时间 < 10ms）。
- [ ] **SFTP 极速文件互传**：纯 Go SFTP 集成，支持 `sshx sftp <alias>` 与文件推拉。
- [ ] **终端会话录制与审计**：集成 asciinema 兼容的 `.cast` 终端操作录制。

---

## 📄 License

MIT License. See [LICENSE](file:///Users/crl/www/self-www/ai/sshx/LICENSE) for details.
