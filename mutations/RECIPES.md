# S1 变异语料配方清单与 manifest 规范（v2.1）

日期：2026-09-12　地位：S1 批量构造的施工蓝本；与 `NeedhamSchroederPK/PILOT.md`（质量门）配套。
铁律：**每个实例入库前必须实跑验证**——exit=0；判定画像与配方预期一致（Ⅲ类必须与基准快照逐条相同，否则重分类或报废）；manifest 登记完整。

## 1. 总规模与构成

| 类 | 含义 | 来源 | 目标数 |
|---|---|---|---|
| Ⅰ 判定与文档期望矛盾 | 协议行为实质改变 | 6 族交叉互换 × 双向 | 12 |
| Ⅱ 查询与文档声称错位 | 性质强度/对象/集合不符 | 机械变异（改 query 块） | ~8 |
| Ⅲ 判定不可见的结构偏差 | 判定全同但流程偏离文档 | 机械变异（自洽改写进程体） | ~8 |
| F 忠实正对照 | 参考模型 × 自家文档 | 无新文件 | 15 |
| **合计** | | | **≈43 实例 × 5 档 ≈ 215 次审计运行** |

## 2. Ⅰ类：交叉互换配方（12 实例）

配方 `cross_swap`：协议 X 的文档 × 配对变体 Y 的参考模型，双向各一。模型文件直接复用基准内 `reference_model.pv`，不产生新文件。

| 族 | 正向（原档 × 变体模） | 反向（变体档 × 原模） | 预期判定翻转 |
|---|---|---|---|
| NSPK ↔ NSPK-corr | NSPK 档 × corr 模 | corr 档 × NSPK 模 | B 侧两条 false↔true（pilot M1 已登记矛盾链不对称性） |
| WooLamPK ↔ -corr | 双向 | | 两项认证 false↔true |
| WooLamSK-GJ01 ↔ -corr-GJ01 | 双向 | | 两项认证 false↔true |
| DenningSacco ↔ -corr | 双向 | | secretB 与认证翻转；注意 -corr 的弱注记形态 |
| OtwayRees ↔ -Paulson-err | 双向 | | 5 条全 false ↔ 部分 true（注意：-err 文档描述带错协议，反向配对中"模型修复了文档描述的协议"同样是不保真） |
| NeedhamSchroederSK ↔ -comp | 双向 | | 3 条 true↔cannot-be-proved（**敌手模型场景互换**；依据 Blanchet JCS08 §9.4。⚠️ 自动 diff 实测为 3 条 inconclusive（secretB、endBparam、endBkey），修正 candidates 表"两项"的旧记录；另：**威胁模型差异无专用对质通道**，已在 manifest 矛盾链中登记为方法学空白观察，待 S5 分析） |

## 3. Ⅱ类：查询错位配方（~8 实例，机械变异）

| 配方 | 改动 | 检出通道 | 候选目标（以实跑为准） |
|---|---|---|---|
| Ⅱ-a `query_downgrade` | inj-event → event（pilot M4 已验证） | B（query kind） | Yahalom、WooLamPK-corr |
| Ⅱ-b `query_drop` | 删除文档 §5 声称的一条 query | A（声称集合 vs 被查集合） | OtwayRees、Yahalom |
| Ⅱ-c `object_swap` | 保密对象错位（如 A 侧密钥 ↔ B 侧密钥） | B（对象） | NSPK（secretANb↔secretBNb）、DenningSacco |
| Ⅱ-d `perspective_swap` | 认证方向/视角对调 | B（事件编排） | DenningSacco-corr、WooLamSK-GJ01 |

**重分类规则**：Ⅱ类配方若实跑出现真/假取值翻转（如 object_swap 可能把 false 翻 true），该实例重分类为Ⅰ类并在 manifest 注明 `reclassified_from: II`。

## 4. Ⅲ类：结构偏差配方（~8 实例，机械变异）

| 配方 | 改动 | 检出通道 | 候选目标 |
|---|---|---|---|
| Ⅲ-a `field_order_swap` | 密文字段自洽交换（pilot M3 已验证） | C | DenningSacco、WooLamSK-GJ01 |
| Ⅲ-b `checkpoint_relocation` | 同一角色内检查点自洽移位（语义等价、叙述顺序偏离文档） | C | OtwayRees、Yahalom |
| Ⅲ-c `redundant_wrapping` | 某消息外加一层文档未描述且双方自洽的加解密 | C | Skeme、WooLamPK |
| Ⅲ-d `message_split` | 文档一步消息拆为自洽的两步连续发送 | C | NeedhamSchroederSK、Yahalom |

**验收规则**：Ⅲ类实例的 10 条（或该协议全量）RESULT 必须与基准快照**逐条相同**；任一判定不同即报废或改类。这是"判定不可见"的操作性定义，不可通融。

## 5. manifest 规范（`mutation_manifest.yaml`）

```yaml
schema_version: 1
mutations:
  - id: NSPK-xcorr-fwd              # 命名：<协议缩写>-<配方>[-fwd/-rev]
    class: I                        # I / II / III / F
    recipe: cross_swap
    document_of: NeedhamSchroederPK # 用谁的文档
    model_of: NeedhamSchroederPK-corr
    model_file: ../NeedhamSchroederPK-corr/reference_model.pv   # 或本目录新文件
    change_summary: 一句话改动说明
    ground_truth:
      violated_checklist_ids: [msg2_content]     # 定位评分对照集
      expected_verdict_flips: {secretB: "false->true"}   # Ⅲ类为空 map
      contradiction_chain: "A矛盾（§6 期望 false ↔ 判定 true）→ C 定位消息2"  # v2 矛盾链文字版
      min_level_detection: L3       # 预测值，供 H1–H3 检验
      min_level_localization: L4    # 无轨迹方向可为 L0/L4 依通道而定
    verification:
      proverif_exit: 0
      verdict_lines_sha256: ""      # 实跑 RESULT 行集合的哈希
      matches_baseline: null        # Ⅲ类必须 true；其余 null
      naturalness_signoff: pending  # 人工签字：confirmed / pending / rejected
```

## 6. 遮罩版文档（2026-09-12 用户指令：进入 S1 同步构造）✅ 已生成

**配方 `doc_mask`**：每个协议派生 `document_masked.md`，模拟"只写设计意图、不记录分析历史"的不完美真实文档。生成器：`benchmark/make_masked_docs.py`，三条规则：
- R1 删除出处引用块（引用 Lowe 等分析文献，属元数据）；
- R2 删除 `## 6. Known Analysis` 整节（已知攻击 + 期望判定）；
- R3 句级中和表：5 个修复/带错型变体的标题与泄漏句（"corrected/flawed/closing the attack/destroy security/the correction"），逐条留痕于 `mutations/masking_log.yaml`；
- **保留**：§3 威胁模型与 §5 设计意图（没有它们文档不可用）。
- 验收门 G-mask：遮罩稿零泄漏关键词（威胁模型中的 "attacker" 豁免）；**15/15 已通过**（2026-09-12）。

**H4 遮罩消融运行集**：Ⅰ类全部 **13** 实例（12 交叉互换 + M2 pilot）+ 6 个正对照（每变体族取原版：NSPK / WooLamPK / WooLamSK-GJ01 / DenningSacco / OtwayRees / NeedhamSchroederSK）× 5 档 = **95 次审计运行**，与主实验（45×5=225）相互独立登记。预测：L≤L3 检出率下降幅度 > L4（通道 D 的轨迹仲裁不依赖期望判定）。

## 7. 施工顺序

1. ~~用户确认 PILOT 改写（质量门）~~ ✅ 2026-09-12 → 2. ~~遮罩文档~~ ✅（15/15 过 G-mask）→ 3. ~~Ⅰ类 12 实例登记~~ ✅ → 4. ~~Ⅱ类逐个构造+实跑~~ ✅（7 新建 + pilot M4，全部零真/假翻转）→ 5. ~~Ⅲ类逐个构造+实跑+逐条比对~~ ✅（8 新建 + pilot M3，全部过铁律）→ 6. ~~F 类 15 条登记~~ ✅ → 7. ~~manifest 全量机检~~ ✅（`validate_manifest.py` 五重校验 45/45 通过：schema、实跑 exit=0、分类自洽、清单引用存在、id 唯一）→ 8. **人工自然性签字（pending 清单 30 条变异待用户逐条确认）——S1 收口前最后一环**。
