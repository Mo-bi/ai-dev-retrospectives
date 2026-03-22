# 🦞 OpenClaw Gateway 故障排查与模型适配全纪实复盘

## 1. 问题背景
用户在 Ubuntu Server 环境下使用 OpenClaw，遇到 WebUI 无法打开、发送消息无回复（一直“转圈”）、以及 Kimi 模型 API 报错等一系列问题。目标是实现自动化运维，由 AI 直接读取报错并修复，无需人工频繁复制粘贴。

## 2. 故障根源分析 (Root Cause)

综合排查发现，该故障是由**三个层面的问题叠加**导致的：

### A. OpenClaw 2026.3.13 版本回归 Bug (#12029)
*   **孤儿消息检测逻辑错误**：该版本错误地将正常的“用户发送消息、等待 AI 回复”判定为“连续用户回合”，从而触发 `Removed orphaned user message` 逻辑，直接把用户的消息从 Session 中删掉。
*   **Session 竞争与死锁**：当一次请求卡住时，Session 锁文件 (`.jsonl.lock`) 不会被释放，导致后续所有消息因为无法获取锁而全部挂起。

### B. Kimi (Moonshot) API 适配兼容性陷阱
*   **非标响应字段**：Kimi K2.5 强制返回 `reasoning_content`，而 OpenClaw 的解析器在某些配置下无法识别该字段，导致进程在解析时静默崩溃或无限期等待。
*   **配置读取路径**：OpenClaw 优先读取 Agent 内部的 `auth-profiles.json`，如果该文件硬编码为 `env` 读取且系统服务未注入环境变量，则会导致 401 错误。

### C. Ubuntu 环境权限与安装问题
*   **安装脏数据**：`npm install -g` 升级时，旧版本的 `node_modules` 目录残留导致 `ENOTEMPTY` 错误，使得升级半途而废，出现“配置版本比程序版本新”的冲突。

## 3. 完整排查与修复时间线

| 步骤 | 操作动作 | 结果/发现 |
| :--- | :--- | :--- |
| **1. 基础接入** | 建立 SSH 免密登录及 alias。 | 成功实现自动化脚本控制。 |
| **2. 环境升级** | 强删旧目录，通过 `npmmirror.com` 镜像重装。 | 成功升级至 `2026.3.13`，解决版本冲突警告。 |
| **3. 端口转发** | 在 Mac 执行 `ssh -L 18888:localhost:18789`。 | WebUI 恢复访问，但消息依然不回复。 |
| **4. Kimi 攻坚** | 注入 `systemd` 环境变量，修改 `auth-profiles.json`。 | 解决了 401 报错，但遇到“孤儿消息”丢弃问题。 |
| **5. 彻底清理** | `pkill -9` 杀掉所有残留进程，`find` 删除 `.lock` 文件。 | 暂时解除了文件锁，但 Kimi 依旧因非标字段挂起。 |
| **6. 模型切换** | 将主模型修改为 **MiniMax-M2.5** 并重启。 | **成功！** MiniMax 完美兼容，回复正常。 |

## 4. 核心修复方案总结 (Workarounds)

### 方案一：针对“消息被吃掉” (通用清理)
当遇到转圈或消息消失时，执行以下“三部曲”：
```bash
# 1. 杀掉所有僵尸进程
sudo pkill -9 -f openclaw && sudo pkill -9 node
# 2. 强删所有 Session 锁文件
find ~/.openclaw -name "*.lock" -delete
# 3. 重启服务
systemctl --user restart openclaw-gateway.service
```

### 方案二：针对 Kimi 兼容性 (配置修正)
在 `openclaw.json` 或 `models.json` 中，确保 Kimi 配置包含：
```json
"reasoning": false,      // 暂时关闭思维链解析
"maxTokens": 16384       // 给足够的长度防止被推理内容塞满
```

### 方案三：针对系统稳定性 (版本建议)
*   **目前最稳方案**：使用 **MiniMax-M2.5**。
*   **降级方案**：如果 3.13 持续不稳定，建议降级至 `2026.3.11`。

## 5. 经验总结
1.  **自动化运维优势**：通过 SSH 接入 Gemini CLI，实现了对远程报错的实时捕获和批量修复，效率远高于手动操作。
2.  **避坑指南**：在国内环境下，OpenClaw 更新必须带上镜像源参数。
3.  **状态监控**：不能只看 `doctor` 的绿色标志，要看 `journalctl` 中的 `orphaned` 和 `locked` 关键字。

---
**复盘人：** Gemini CLI
**日期：** 2026-03-22
