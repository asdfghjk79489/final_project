# 开发计划

| 任务 | 前置条件 | 实现文件 | 验收命令 | 完成情况 |
| --- | --- | --- | --- | --- |
| 0 通读协议与基准演示 | 无 | 无 | `python demo.py --baseline`、`python run_public_tests.py` | 已完成：基准演示随机/轮询/最小负载均为 87.5%；初始 0/30 |
| 1 写规格与计划 | 任务 0 | docs/SPEC.md、docs/PLAN.md | 本地提交并核对文档 | 已完成（8c1e0aa） |
| 2 阶段一：注册表与能力查询 | 任务 1 | student.py | `python run_public_tests.py` 用例 01–08 | 已完成（e89dcbc，01–08 PASS） |
| 3 阶段一：请求转发、指定派发与回执关联 | 任务 2 | student.py | 用例 09–12、28、29；第一阶段手工验收 | 已完成（e89dcbc，全部 PASS） |
| 4 阶段二：故障改路与旧回执过滤 | 任务 3 | student.py | 用例 03、04、27、30 | 已完成（e89dcbc，全部 PASS） |
| 5 阶段二：容量排队、前驱与并行汇合 | 任务 4 | student.py | 用例 13、18–24 | 已完成（e89dcbc，全部 PASS） |
| 6 阶段二：超时、取消与同刻顺序 | 任务 5 | student.py | 用例 25、26；30/30 | 已完成（e89dcbc，30/30，50.00/50） |
| 7 阶段二/三：custom 策略系统调优 | 任务 6 | student.py | `python demo.py --group 1 --size 20 --seed 42 --trace`、`python demo.py --group 8 --size 600 --seed 42` | 已具备基础打分函数，待 8 组场景系统调参 |
| 8 阶段三：frontend、对照实验与报告 | 任务 7 | frontend/、results/、report/REPORT.docx、student_tests/、docs/AI_LOG.md、docs/ACCEPTANCE.md | 四张图、3 个自拟测试、PR 核对 | 待实施 |

阶段依赖：先有 SPEC 与 PLAN，再实现 student.py；每个阶段以公开测试用例通过为进入下一阶段的条件。提交 PR 前需核对标题、分支、版本与纸质版报告。
