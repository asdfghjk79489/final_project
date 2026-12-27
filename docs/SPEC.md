# 系统规格（第一阶段：跑通一次任务交换）

## 1. 用户需求与场景

实现一台面向 AI Agents 的应用层交换机。请求方只知道要做什么（能力）或指定接收方（节点 ID），交换机依据注册表、能力、容量和截止时间选择执行节点，追踪执行过程，把结果交回请求方。本阶段先跑通一次完整交换：注册 A、B，查询 math 服务，向指定节点派发任务 T1，核对回执只交付一次，最后确认 active 为空并保存前后两次快照。

## 2. 交换对象与协议

输入事件（含 type、time、mode）：

| 事件 | 字段 | 语义 |
| --- | --- | --- |
| register | agent{id, skills, capacity, delay, cost} | 注册或更新节点；重复注册更新能力并保留占用 |
| offline | id | 节点下线，原执行任务回到等待队列（后续阶段） |
| discover | skill、target | 按能力和可选目标查询在线节点，包含忙节点 |
| request | task{id, skill, deadline, deps, target} | 提交任务；重复编号忽略 |
| done | id、agent | 任务回执，仅接受当前匹配的执行节点 |
| cancel | id | 撤销尚未结束的任务（后续阶段） |
| tick | 可选 id | 检查到期任务（后续阶段） |

输出动作：`["found", [id,...]]`、`["start", task_id, agent_id]`、`["result", task_id]`、`["expire", task_id]`、`["reject", task_id]`、`["cancelled", task_id]`；无动作返回 `[]`。`snapshot()` 返回 `{"online": [...], "waiting": [...], "active": {...}}`，在线节点按 ID 升序，等待队列按入队顺序，活动任务映射到执行节点。

## 3. 状态与状态转换

| 状态 | 含义 |
| --- | --- |
| nodes | id → agent 属性字典（在线注册表） |
| tasks | task_id → 任务属性字典（已提交任务） |
| waiting | task_id 列表，按入队顺序 |
| running | task_id → node_id（占用该节点一个并发位） |
| completed | 已成功交付的任务编号集合 |
| cursor / rng | 轮询游标与固定种子 42 的随机源 |

转换规则（第一阶段核心）：
1. register：写入或覆盖 nodes[id]，不改动 running 与 waiting，返回 `[]`。
2. discover：在在线节点中筛选 skill 匹配且 target 匹配者，按 ID 升序返回 `["found", ids]`。
3. request：重复 task.id 直接返回 `[]`；无能力匹配或目标不存在时立即返回 `["reject", id]`；否则入 waiting 并按 mode 调度，返回 `["start", id, node_id]`。
4. done：仅当 running.get(id) == agent 时有效，返回 `["result", id]`，释放并发位并标记 completed；否则忽略并返回 `[]`。
5. snapshot：只读返回上述三个字段，不改变任何状态。

## 4. 资源与实现约束

- 节点并发位由 `sum(1 for n in running.values() if n == node_id) < capacity` 判定；start 时节点必须在线、能力匹配、target 匹配、未满且 `now < deadline`。
- 单个任务最多交付一次；回执必须核对执行者归属，防止旧回执重复交付。
- 仅用 Python 3.12 标准库与教师提供的 baselines.py；标准输出留给协议 JSON，调试信息写 sys.stderr；单次响应不超过 64 KiB、4 秒。
- 每组场景从新的 Switch 实例开始；不读取评测文件，不硬编码答案。

## 5. 验收条件

- 第一阶段验收：注册 A、B；`discover(skill="math")` 返回 `["found", ["A", "B"]]`；向指定节点 A 提交 T1 返回 `[["start","T1","A"]]`；A 的 done 返回 `[["result","T1"]]`；两次快照前后一致且最终 active 为空。
- 公开测试命令 `python run_public_tests.py`，第一阶段至少覆盖 01 注册、02 重复注册、05 按 ID、06 按能力、07 能力缺失、08 能力变化、09 转发、10 关联结果、11 指定接收端、12 无路由、28 重复请求、29 运行快照。
- 后续阶段（故障改路、容量排队、前驱与并行汇合、超时与取消、custom 策略）在 PLAN.md 中单列，接口保持兼容。

## 6. 时序图

### 6.1 成功交换时序

```mermaid
sequenceDiagram
    participant U as 请求方/操作台
    participant S as Switch
    participant A as Agent A
    U->>S: register(A: math, cap=1, delay=2, cost=2)
    S-->>U: []
    U->>S: register(B: math, cap=1, delay=5, cost=2)
    S-->>U: []
    U->>S: discover(skill=math)
    S-->>U: [["found",["A","B"]]]
    U->>S: request(T1, skill=math, target=A, deadline=15)
    S-->>U: [["start","T1","A"]]
    Note over S: running["T1"]="A"，占用 A 一个并发位
    A->>S: done(id=T1, agent=A)
    S-->>U: [["result","T1"]]
    Note over S: 释放 A，completed.add("T1")
    U->>S: snapshot()
    S-->>U: {"online":["A","B"],"waiting":[],"active":{}}
```

### 6.2 故障恢复时序

```mermaid
sequenceDiagram
    participant U as 请求方/操作台
    participant S as Switch
    participant A as Agent A
    participant B as Agent B
    U->>S: register(A)、register(B)
    U->>S: request(T1, skill=math, deadline=15)
    S-->>U: [["start","T1","A"]]
    U->>S: offline(id=A)（第 1 秒）
    Note over S: 删除 A，T1 从 running 回到 waiting 队首
    S-->>U: [["start","T1","B"]]
    A->>S: done(id=T1, agent=A)（第 2 秒，旧回执）
    S-->>U: []
    Note over S: running["T1"]=="B"，核对执行者不符，忽略旧回执
    B->>S: done(id=T1, agent=B)（第 3 秒）
    S-->>U: [["result","T1"]]
    U->>S: snapshot()
    S-->>U: {"online":["B"],"waiting":[],"active":{}}
```

