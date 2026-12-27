# 验收记录

| 场景 | 预期 | 实际 | 命令及证据路径 | 提交编号 |
| --- | --- | --- | --- | --- |
| 基准演示与初始测试 | 两节点八请求打印三策略指标；初始 0/30 | random/round_robin/least_load 均为 87.5%，成本 4.86/4.29/5.43；初始 0/30 基础功能 0.00/50 | `python demo.py --baseline`、`python run_public_tests.py` | 8c1e0aa（基线） |
| 第一阶段：注册与能力查询 | register A/B 返回 []；discover(math) 返回 `[["found",["A","B"]]]` | 完全一致 | 第一阶段验收脚本（见下方记录）；docs/SPEC.md 第 6.1 节时序图 | e89dcbc |
| 第一阶段：单次派发与回执 | request(T1,target=A) 返回 `[["start","T1","A"]]`；done(T1,A) 返回 `[["result","T1"]]`；重复 done 返回 [] | 完全一致 | 第一阶段验收脚本；公开用例 09、10、11、28 | e89dcbc |
| 第一阶段：前后快照 | 活动期 `active={"T1":"A"}`；结束后 `online=["A","B"], waiting=[], active={}` | 完全一致 | 第一阶段验收脚本；公开用例 29 | e89dcbc |
| 公开测试全集 | 30 个用例逐步动作与快照一致 | 30/30 PASS，基础功能 50.00/50 | `python run_public_tests.py` | e89dcbc |
| 仿真器小规模联调 | 四种策略不触发 ValueError，返回 R/L/C/J 指标 | random/round_robin/least_load/custom 均为 rate=1.0；cost 5.40/5.65/5.30/4.55 | `python demo.py --group 1 --size 20 --seed 42` | e89dcbc |

第一阶段验收脚本输出（本地实跑）：

~~~text
register A         -> []
register B         -> []
snapshot before    -> {'online': ['A', 'B'], 'waiting': [], 'active': {}}
discover math      -> [['found', ['A', 'B']]]
request T1 -> A    -> [['start', 'T1', 'A']]
snapshot active    -> {'online': ['A', 'B'], 'waiting': [], 'active': {'T1': 'A'}}
done T1 A          -> [['result', 'T1']]
snapshot after     -> {'online': ['A', 'B'], 'waiting': [], 'active': {}}
stale done T1 A    -> []
~~~

两次测试先失败后通过的真实记录将在 student_tests/ 建立时补充，本阶段不伪造失败证据。
