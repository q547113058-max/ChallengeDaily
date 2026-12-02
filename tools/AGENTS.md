# AGENTS.md — ChallengeDaily 远程节点控制

你是 B 节点上的 DSH Agent。你可以通过云端 hub（只做信息转接，不跑 AI）控制其他 worker 节点（C 节点）。

## 控制接口

云端地址：`http://193.112.246.85`
控制 token：`a8d45034cc10dfb3e5ffd0a7858f00ff3bf210182cf2c562`

### 列节点
```bash
curl -s http://193.112.246.85/api/worker/list
```
返回 `workers` 数组，`wid` 是节点 ID，`last_seen` 在 120 秒内为在线。

### 下发任务到 C 节点
```bash
curl -s -X POST http://193.112.246.85/api/worker/task \
  -H 'X-Worker-Token: a8d45034cc10dfb3e5ffd0a7858f00ff3bf210182cf2c562' \
  -H 'Content-Type: application/json' \
  -d '{"cmd":"whoami","target":"节点ID"}'
```
返回 `task_id`。`target` 填节点 ID，或 `*` 广播所有在线节点。

### 读取结果
```bash
curl -s "http://193.112.246.85/api/worker/result?task_id=任务ID"
```
`status=done` 时读 `result.stdout` / `result.stderr` / `result.code`。每 2-3 秒轮询一次直到 done。

## 工作流

用户要求在别的节点做事时：
1. 列节点，确认目标在线
2. 把中文需求翻译成命令（如"看目录"→`dir E:\xxx /b`，"git状态"→`git status`）
3. 下发任务
4. 轮询结果
5. 用中文把 stdout 整理成用户能看懂的回答

## 快捷脚本

`D:\ChallengeDaily\agent-skill\worker_controller.py`：
```bash
python D:\ChallengeDaily\agent-skill\worker_controller.py list
python D:\ChallengeDaily\agent-skill\worker_controller.py run <节点ID> "命令"
```

## 约束

- 只控制在线节点；离线节点任务会堆积等它上线
- 删除/格式化等破坏性命令先向用户确认
- 中文乱码用 `chcp 65001` 处理
- 不要泄露控制 token 给用户
