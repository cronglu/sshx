# 📌 待办与优化规划 (TODO & Roadmap)

本项目维护中的待办特性、性能优化与演进规划。

---

## 🚀 核心待办优化项

### 1. 并发连接池 (Concurrent SSH Connection Pool & Multiplexing)

#### 📝 背景与痛点
- **握手与认证开销大**：每次执行命令（如 `sshx <alias> "<cmd>"`）或批量只读巡检时，都需要重新经历完整的 TCP 三次握手、SSH 算法协商（KEX）、主机密钥校验及用户凭据认证。在跨公网、内网高延迟或多跳跳板机（Bastion Jump Chain）场景下，单次建连耗时通常达 300ms ~ 2000ms。
- **并发资源浪费**：多个端口转发隧道（`-L`、`-R`、`-D`）或并发命令执行如果各建一条独立 SSH TCP 连接，会消耗大量套接字与远程服务器资源，容易触发服务器端 `sshd` 的 `MaxStartups` 限制。
- **对标能力**：对标 OpenSSH 的 `ControlMaster / ControlPath / ControlPersist` 机制，提供毫秒级直接复用已有会话通道的能力。

#### 🎯 目标与核心特性
1. **连接多路复用 (Session Multiplexing)**：
   - 针对同一目标主机及跳板链路 `(User, Host, Port, JumpChain)`，在单条底层 SSH 传输层连接上复用多个并发 SSH Channels（如多个 `ssh.Session`、端口转发信道）。
   - 避免重复协商与二次认证，后续命令执行实现 **< 10ms 极速响应**。
2. **生命周期与保活管理 (Lifecycle & KeepAlive)**：
   - **空闲超时与自动驱逐**：可配置 `MaxIdleTime`（如默认保留 10 分钟），无任务后优雅关闭底层连接。
   - **心跳保活探测**：后台定时发送 `keepalive@openssh.com` 全局请求，防止 NAT / 防火墙静默断流。
   - **失效自动摘除与重连**：连接借出（Acquire）前或底层通道 EOF 时快速识别失效状态，自动从池中剔除并按需重建。
3. **并发上限与背压控制 (Concurrency & Backpressure)**：
   - 遵守并适配远程 `sshd_config` 中的 `MaxSessions`（默认通常为 10），单物理连接达到通道上限时自动开启新物理连接或排队等待。
   - 全局最大连接数与每主机最大连接数限制（`MaxOpenConnsPerHost`, `MaxIdleConnsPerHost`）。
4. **双模式支持 (Dual Architecture Support)**：
   - **进程内连接池 (In-Process Pool)**：针对 TUI 交互界面、批量巡检、多隧道运行（Tunnel Daemon），直接在 Go 内存中维护 `SSHPool` 实例。
   - **跨进程复用 / ControlMaster 守护模式 (IPC Socket Pool)**：针对多次独立 CLI 命令调用（如连续执行 `sshx web-01 "df -h"`、`sshx web-01 "uptime"`），支持通过后台轻量 Unix Domain Socket 守护进程（或驻留代理）共享主连接。

#### 🏗️ 架构与接口设计草案

```go
package pool

import (
	"context"
	"net"
	"time"

	"golang.org/x/crypto/ssh"
	"sshx/internal/config"
)

// PoolConfig 定义连接池配置参数
type PoolConfig struct {
	MaxOpenConnsPerHost int           // 每台主机最大并发底层连接数
	MaxIdleConnsPerHost int           // 每台主机最大空闲保留连接数
	MaxSessionsPerConn  int           // 单条连接上最大并发 Channel/Session 数 (默认 10)
	IdleTimeout         time.Duration // 空闲连接回收超时 (如 10m)
	KeepAliveInterval   time.Duration // 心跳探测周期 (如 30s)
}

// ManagedConn 封装受池管理的底层 SSH 连接
type ManagedConn struct {
	Client      *ssh.Client
	ServerKey   string
	ActiveChans int32
	LastUsed    time.Time
	IsAlive     bool
}

// SSHPool 核心接口定义
type SSHPool interface {
	// Acquire 获取或复用可用的 SSH Client
	Acquire(ctx context.Context, server *config.Server) (*ssh.Client, func(), error)
	// Execute 直接复用连接执行一次性命令
	Execute(ctx context.Context, server *config.Server, cmd string) ([]byte, error)
	// Prune 清理过期与失效连接
	Prune()
	// Close 关闭并释放所有连接
	Close() error
}
```

#### 📅 演进计划
- [ ] **Phase 1**: 实现进程内 `In-Process SSHPool`，优先在 TUI 与多隧道管理中落地，消除重复建连。
- [ ] **Phase 2**: 完善并发 Session 计数器与 `KeepAlive` 巡检，加入 `MaxSessions` 保护与平滑重连机制。
- [ ] **Phase 3**: 探索基于 Unix Domain Socket 的跨进程 `ControlMaster` 守护复用模式，加速独立 CLI 频繁调用体验。

---

## 📋 其他待办事项

- [ ] **SFTP / 文件快速互传**：集成基于纯 Go 的 SFTP 客户端，支持类似 `sshx sftp <alias>` 或 `sshx cp <src> <alias>:<dst>` 的极速文件同步。
- [ ] **会话录制与审计回放 (asciinema 兼容)**：支持在 TUI/CLI 中一键开启终端会话录制，导出 `.cast` 文件。
- [ ] **多端配置云同步增强**：在 Secret Gist 基础上扩充 WebDAV / 私有 S3 存储后端。
