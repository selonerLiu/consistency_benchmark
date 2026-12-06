# S4 交叉核验报告 — NeedhamSchroederSK-comp

核验范围：document.md ↔ checklist.yaml ↔ verdict_snapshot.json（实跑 + EXPECTPV 双源）。**LLM 草稿，待人工核验（附录 B/C 的 D3/K3 环节）。**

## 1. 性质映射一致性（清单 expected_verdict ↔ 快照实测）

| 性质 | 侧面 | 查询 | 期望判定 | 快照实测 | 一致 | 弱注记 |
|---|---|---|---|---|---|---|
| P1 | A | `attacker(secretA)` | true | true | ✅ | — |
| P1 | B | `attacker(secretB)` | inconclusive | inconclusive | ✅ | — |
| P2 | - | `inj-event(endAparam) ==> inj-event(beginAparam)` | true | true | ✅ | — |
| P2 | - | `inj-event(endAkey) ==> inj-event(beginAkey)` | true | true | ✅ | — |
| P3 | - | `inj-event(endBparam) ==> inj-event(beginBparam)` | inconclusive | inconclusive | ✅ | (but event(endBparam(@session1,x,y)) ==> event(beginBparam(v_8,x,y)) is true.) |
| P3 | - | `inj-event(endBkey) ==> inj-event(beginBkey)` | inconclusive | inconclusive | ✅ | (but event(endBkey(@session1,x,y,z)) ==> event(beginBkey(v_8,x,y,z)) is true.) |

## 2. 质量门机检结果

- G1（参考模型实跑 + 快照）：✅ 退出码 0，8 条 RESULT 冻结
- EXPECTPV 内嵌基准：✅ 实跑与内嵌基准完全一致（8 条）
- G2（文档无 ProVerif 语法残留）：✅ 零命中
- G3（清单逐条溯源）：✅ 零缺失
- 性质映射一致性：✅ 6/6 条查询一致
- G4（核验人签字）：⏳ 待人工核验（本报告为机检草稿）
- G5（模型身份登记）：⏳ 待登记真实实验所用 LLM

## 3. 结论

机检全部通过；条目**达到入库候选标准**，待人工复核后正式入库。
