# AI 协作记录

| 问题与提示词摘要 | 建议 | 采纳或拒绝理由 | 验证结果 | 提交编号 |
| --- | --- | --- | --- | --- |
| 第一阶段如何核对回执且防止旧回执重复交付 | 用 `running.get(task_id) == agent` 核对当前执行归属，仅在匹配时交付 result 并写入 completed | 采纳：协议要求节点离线后旧回执失效，且单个任务最多交付一次；仅按任务 ID 判断会误交付 | 用例 10、13、30 PASS；第一阶段验收中 stale `done(T1,A)` 返回 `[]` | e89dcbc |
| 节点下线时已派发任务如何处理 | 从 nodes 删除该节点，把 running 中属于它的任务按原顺序插回 waiting 队首并立即调度 | 采纳：规范要求原执行任务回到等待队列且允许立即改路；已支付费用由仿真器独立记录，不退还 | 用例 03、04、27、30 PASS；故障恢复时序见 docs/SPEC.md 第 6.2 节 | e89dcbc |
| 是否引入第三方库实现调度或界面 | 拒绝，核心 student.py 仅用标准库与 baselines.py | 采纳拒绝意见：评测环境禁网、仅提取 student.py，且限制 1 CPU / 192 MiB | `python run_public_tests.py` 30/30 PASS；`python demo.py --group 1 --size 20 --seed 42` 四策略无异常中断 | e89dcbc |
