# S4 交叉核验报告 — NeedhamSchroederPK

核验范围：document.md ↔ checklist.yaml ↔ verdict_snapshot.json（实跑 + EXPECTPV 双源）。**LLM 草稿，待人工核验（附录 B/C 的 D3/K3 环节）。**

## 1. 性质映射一致性（清单 expected_verdict ↔ 快照实测）

| 性质 | 侧面 | 查询 | 期望判定 | 快照实测 | 一致 | 弱注记 |
|---|---|---|---|---|---|---|
| P1 | - | `attacker(secretANa)` | true | true | ✅ | — |
| P1 | - | `attacker(secretANb)` | true | true | ✅ | — |
| P2 | - | `attacker(secretBNa)` | false | false | ✅ | — |
| P2 | - | `attacker(secretBNb)` | false | false | ✅ | — |
| P3 | - | `inj-event(endAparam) ==> inj-event(beginAparam)` | true | true | ✅ | — |
| P3 | - | `inj-event(endAfull) ==> inj-event(beginAfull)` | true | true | ✅ | — |
| P4 | - | `inj-event(endBparam) ==> inj-event(beginBparam)` | false | false | ✅ | (even event(endBparam(x,y)) ==> event(beginBparam(x,y)) is false.) |
| P4 | - | `inj-event(endBfull) ==> inj-event(beginBfull)` | false | false | ✅ | (even event(endBfull(x1,x2,x3,x4,x5,x6)) ==> event(beginBfull(x1,x2,x3,x4,x5,x6)) is false.) |

## 2. 质量门机检结果

- G1（参考模型实跑 + 快照）：✅ 退出码 0，10 条 RESULT 冻结
- EXPECTPV 内嵌基准：✅ 实跑与内嵌基准完全一致（10 条）
- G2（文档无 ProVerif 语法残留）：✅ 零命中
- G3（清单逐条溯源）：✅ 零缺失
- 性质映射一致性：✅ 8/8 条查询一致
- G4（核验人签字）：⏳ 待人工核验（本报告为机检草稿）
- G5（模型身份登记）：⏳ 待登记真实实验所用 LLM

## 3. 结论

机检全部通过；条目**达到入库候选标准**，待人工复核后正式入库。
