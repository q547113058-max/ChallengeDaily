---
name: 远程节点控制
description: 当需要在其他 worker 节点（C 节点）上执行命令、查看文件、跑脚本、部署任务时，通过云端 hub 下发任务并收集结果。用户说"让某节点做什么"、"在其他机器执行"、"看看 C 节点的文件"等时使用。
---

# 远程节点控制（通过云端 hub）

你（B 节点的 DSH Agent）可以通过云端 hub 控制其他 worker 节点（C 节点）。
云端 hub 只做**信息转接**：你提交任务 → C 节点执行 → 结果回传给你解读。

## 云端接口

基础地址：`http://193.112.246.85`
控制 token：`a8d45034cc10dfb3e5ffd0a7858f00ff3bf210182cf2c562`

### 1. 查看在线节点

```bash
curl -s http://193.112.246.85/api/worker/list
```

返回 `workers` 数组，每个节点有 `wid`（节点 ID）、`last_seen`、`ip`。
心跳在 120 秒内为在线。

### 2. 下发任务到指定节点

```bash
curl -s -X POST http://193.112.246.85/api/worker/task \
  -H 'X-Worker-Token: a8d45034cc10dfb3e5ffd0a7858f00ff3bf210182cf2c562' \
  -H 'Content-Type: application/json' \
  -d '{"cmd":"whoami","target":"节点ID","timeout":300}'
```

- `cmd`：要执行的命令（Windows 用 cmd/PowerShell 语法）
- `target`：节点 ID（如 `DESKTOP-xxx`），或 `*` 广播所有在线节点
- 返回 `task_id`

### 3. 等待并读取结果

```bash
curl -s "http://193.112.246.85/api/worker/result?task_id=任务ID"
```

返回里 `status` 为 `done` 时，`result.stdout` / `result.stderr` / `result.code` 就是执行结果。
任务完成前是 `pending` 或 `assigned`，每 2-3 秒轮询一次，直到 `done`。

## 标准工作流

1. **先列节点**：确认目标节点在线（`last_seen` 新鲜）。
2. **翻译需求**：把用户的中文需求转成具体命令。
   - "看看 E:\xxx 有哪些文件" → `dir E:\xxx /b`
   - "查 git 状态" → `cd /d E:\项目 && git status`
   - "读取某文件" → `type 文件路径`
3. **下发**：POST `/api/worker/task`，带上 cmd 和 target。
4. **轮询结果**：每 2-3 秒查 `/api/worker/result`，直到 done。
5. **解读回报**：把 stdout 整理成用户能懂的回答；有 stderr 或非零 code 要说明。

## 约束

- 只控制**在线**节点；离线节点下发的任务会堆积，等它上线才执行。
- 命令在 C 节点本机执行，**只对你信任的节点下发**。
-  destructive 命令（删文件、格式化）要先向用户确认。
- 结果里的中文可能显示乱码（GBK/UTF-8 差异），必要时用 `chcp 65001`。
- 单次任务默认 300 秒超时，长任务要加大 timeout。

## 快捷脚本

工作区里有 `worker_controller.py`（主控台），可以不用手写 curl：

```bash
# 列节点
python worker_controller.py list

# 下发并等待结果
python worker_controller.py run <节点ID> "whoami"

# 广播
python worker_controller.py broadcast "echo hi"
```

脚本位置：随本 skill 一起放在工作区，或从
`http://193.112.246.85/updates/worker_controller.py` 下载。

## 示例对话

用户："让 DESKTOP-EMFEN7R 看看 E:\1688-listing-project 有什么"
你：
1. `curl -s http://193.112.246.85/api/worker/list` 确认节点在线
2. POST task: `{"cmd":"dir E:\\1688-listing-project /b","target":"DESKTOP-EMFEN7R-..."}`
3. 轮询 result 直到 done
4. 回报："该目录有 1688-listing-project、BGM、codex 等..."
