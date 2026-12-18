# 注塑工厂 MES 选型方案

> 场景：注塑成型工厂（卧式注塑机 + 机械手 + 模温机 + 干燥机）　|　路线：GitHub 开源自部署
> 调研日期：2026-12-18　|　所有 Star / 许可证 / 提交时间均为 2026-12-18 通过 GitHub API 实时核验
> 关联前序文档：《注塑模具定位与管理方案》（2026-12-08）、《独立工单-模具绑定表 设计确认稿》（2026-12-12）

---

## 一、结论先行

1. **主选 `HoneyMeta/SmartMOM`（★18，AGPL-3.0）。** 它是本次核验中**唯一开源版内置注塑行业包**的 MES，且自带完整的模具台账与寿命管理模块，与 12-08 方案中"累计冲次 / 寿命预警 / 保养触发"的自研需求高度重合。
2. **它会显著缩小 12-08 方案的自研范围。** 12-08 方案估算"模具专属字段与业务规则"需自研（8,000–12,000 元人力）；SmartMOM 的 `eam_ext/tooling.py` 已实现领用归还、送修、寿命策略分档、模次寿命、点检有效期。**这部分自研预算可重新评估**。
3. **最大风险是成熟度，不是功能。** 该仓库 2026-11-12 才建，★18，代码量 985 个文件条目。有商业公司（蜂元科技）背书且 12-17 仍在提交，但**生产环境承载能力未经第三方验证**，必须先做 POC。
4. **许可证是硬约束。** AGPL-3.0 双许可：自建自用合规；若要对外提供 SaaS 或随产品分发，必须购买商业授权。
5. **不推荐 `ricefishtech/industry4.0-mes`（★521）。** 星最多但**无 LICENSE 文件**，商用存在法律风险；且最后提交 2026-02-12，已停更 10 个月。
6. **`DreamwayChan/aicraft-injection-molding-studio` 不是 MES，是工艺工具。** 它是注塑工艺 HMI（科学注塑首件计算、缺陷闭环），无生产管理能力，**可作为 SmartMOM 的工艺侧补充，不能替代**。

---

## 二、候选清单（2026-12-18 实时核验）

| 项目 | Star | 许可证 | 语言 | 建仓 | 最后提交 | 注塑适配 | 结论 |
|---|---|---|---|---|---|---|---|
| [HoneyMeta/SmartMOM](https://github.com/HoneyMeta/SmartMOM) | 18 | AGPL-3.0-or-later（双许可） | Python / Vue 3 | 2026-11-12 | 2026-12-17 | **★★★★★** 开源版内置注塑行业包 + 模具寿命模块 | **✅ 主选** |
| [Mes-Open/OpenMes](https://github.com/Mes-Open/OpenMes) | 230 | AGPL-3.0 | PHP | 2026-02-16 | 2026-12-17 | ★★★ README 明确列 plastics 行业；**无中文界面** | ⚠️ 备选（需汉化） |
| [SMEWebify/WebErpMesv2](https://github.com/SMEWebify/WebErpMesv2) | 231 | LGPL-3.0 | PHP / Laravel | 2021-07-27 | 2026-12-17 | ★★★ 面向钣金/机加/**模具车间**的 ERP+MES，工艺路线/BOM/有限产能 | ⚠️ 备选（偏 ERP，重） |
| [DreamwayChan/aicraft-injection-molding-studio](https://github.com/DreamwayChan/aicraft-injection-molding-studio) | 54 | MIT | TypeScript / Vue 3 | 2026-12-01 | 2026-12-16 | ★★★★ **注塑专用**，但仅工艺 HMI | 🔧 工艺侧补充 |
| [metaxk-company/free-mes](https://github.com/metaxk-company/free-mes) | 462 | GPL-3.0 | PLpgSQL | 2023-07-14 | 2026-03-07 | ★★ 无注塑专用设计，**已停更 9 个月** | ❌ 淘汰 |
| [ricefishtech/industry4.0-mes](https://github.com/ricefishtech/industry4.0-mes) | 521 | **无 LICENSE** | Java | 2017-07-24 | 2026-02-12 | ★★ 星最多但**授权缺失 + 停更** | ❌ 淘汰（法律风险） |
| [agentthink/Indu-mom](https://github.com/agentthink/Indu-mom) | 27 | AGPL-3.0 | Python | 2026-11-15 | 2026-11-15 | — **是 SmartMOM 的旧版副本** | ❌ 重复项，不评估 |

**关于 `agentthink/Indu-mom`**：其 README 通篇为 "HoneyMOM"，徽章指向 `HoneyMeta/HoneyMOM`，而 `HoneyMeta/HoneyMOM` 已 301 永久重定向至 `HoneyMeta/SmartMOM`。SmartMOM 配置项中 `MOM_PACKS` 的旧名为 `HM_PACKS`，印证项目原名 HoneyMOM。**该仓库是项目更名前的副本，已过时，不应作为独立候选。**

---

## 三、主选深度评估：HoneyMeta/SmartMOM

### 3.1 注塑行业包（开源版内置，已核验代码存在）

路径 `smartmom/packs/injection/pack.json`，`license: "free"`，`kind: "industry"`。同目录另有 `assembly`（装配）、`foundry`（铸造）、`machining`（机加工）、`common` 四个包。**注塑包在开源版内，不属于商业版付费包。**

| 维度 | 开箱内容 |
|---|---|
| 工序 | 原料干燥 → 注塑成型 → 去浇口/修边 → 焊接（超声/热板） |
| 设备类型 | 注塑机、干燥机、模温机、取件机械手、冷水机、粉碎机 |
| 缺陷代码 | 短射、飞边、缩痕等，分类 `molding`（注塑成型） |
| 检验模板 | 注塑首件、巡检、粒料来料检验 |
| 作业指导 | 开机、换模（SMED）、原料干燥 |
| 点检模板 | 日保（D）按设备类型分项：注塑机查液压油位油温/料筒加热圈/安全门联锁/顶针润滑/喷嘴漏胶；干燥机查滤网/露点；模温机查水路渗漏；机械手查原点/气压/安全光栅；冷水机查冷凝器；粉碎机查刀片磨损。月保（M）覆盖注塑机/模温机/冷水机 |
| KPI | 成型周期达成率（目标 95%）、平均换模时间（目标 30 min）、注塑一次合格率（目标 98.5%）、水口料比例（目标 8%）、**模具寿命消耗（目标 80%）** |
| 报表 | 注塑缺陷排列、**模具模次与寿命**、注塑机报工（按机台） |

**演示数据**（`packs/injection/demo.json`）：某汽车内饰件注塑厂，3 台注塑机（350T×2 + 160T）+ 干燥机/模温机/机械手，两班 12 小时，3 副模具含模次与寿命，2 张演示工单。**可直接导入验证，无需自建测试数据。**

### 3.2 模具台账模块（与 12-08 方案直接相关）

路径 `smartmom/eam_ext/tooling.py`，前端 `web/src/pages/EamToolingLife.vue`。已实现：

| 能力 | 实现方式 | 与 12-08 方案对照 |
|---|---|---|
| 领用 / 归还 / 送修 | 事务状态机：领用→`on_machine`、归还→`in_stock`、送修发出→`out`、送修返回→`in_stock`，联动模具状态、所在设备、位置、移模记录 | 覆盖 12-08「领用归还」需求 |
| 寿命策略分档 | `tooling_policy` 表按对象/分类/类型/权属匹配，优先级数字小者先；watch 70% / yellow 85% / red 95% 三档 | **12-08 方案的 80% 预警阈值可配置** |
| 模次寿命 | 寿命比例、剩余模次、月均用量（近 180 天快照折 30 天）、**"还能用几个月"预测**、建议动作 | **超出 12-08 方案预期**（原方案只做阈值预警，未做剩余寿命预测） |
| 超寿命处置 | 三种策略：`block` 禁止领用 / `notify` 通知后可用 / `allow` 允许继续 | 对应 12-08「100% 锁定」 |
| 寿命事先通知 | 独立权限点 `eam.tooling.notice` | 对应 12-08「消息推送」 |
| 点检有效期 | 有效期字段 + 超期校验 | 对应 12-08「保养周期」 |
| 主数据中心发布 | 发布到 ERP / 开放平台事件 | 对应 12-08「MES/ERP 对接」 |

**判断**：12-08 方案中「模具专属字段与业务规则」的自研项，SmartMOM 已覆盖约 80%。剩余需自研的是**声光主机 SDK 对接**（2.4G 寻物基站）和**机台 PLC 锁定**——这两项与 MES 无关，无论选哪款 MES 都要做。

### 3.3 部署与运维

```bash
git clone https://github.com/HoneyMeta/SmartMOM.git
cd SmartMOM
docker compose up          # 演示模式
# 生产模式（无演示数据，首次启动要求创建管理员）：
docker compose -f docker-compose.yml -f docker/compose.production.yml up -d
```

| 项 | 内容 |
|---|---|
| 容器 | `mom`（API + Web UI，端口 8900）、`db`（PostgreSQL 17）、`replayer`（回放 24 小时演示数据） |
| 后端 | Python / FastAPI / SQLAlchemy 2.0 |
| 数据库 | PostgreSQL（正式）或 SQLite（仅试用） |
| 前端 | Vue 3 |
| 设备采集 | MQTT、Sparkplug B、OPC UA、Modbus TCP、HTTP push、SQL 中转表 |
| 依赖 | 13 个 Python 包，含 `psycopg`、`openpyxl`、`python-docx`、`pdfplumber`、`pypdfium2` |
| 交付物 | `docs/实施模板/`（调研表、业务蓝图、主数据清单、上线检查清单、试运行验收单、培训计划）、`docs/接入规范/`（数据接入规范、点表模板） |
| AI 能力 | 默认关闭，需管理员在 System → AI features 逐项开启；需配置 OpenAI 兼容端点 |

**注意**：`replayer` 默认回放的是**铸造厂**演示数据（`foundry-housing`）。要看注塑演示，需导入注塑行业包及其 demo 数据。

### 3.4 许可证约束

双许可（`COMMERCIAL-LICENSE.md` 原文）：

| 场景 | 是否需商业授权 |
|---|---|
| 在自己工厂内部部署运行（未修改） | ❌ 不需要 |
| 修改后仍以 AGPL 开源、且向所有网络用户提供源码 | ❌ 不需要 |
| 评估、教学、研究 | ❌ 不需要 |
| 随产品分发给客户且不开源 | ✅ **需要** |
| 作为 SaaS / 托管 MES 对外提供且不开源 | ✅ **需要** |

**对本场景的判断**：注塑工厂自建自用，属第一行，**不需要商业授权**。若未来要把这套系统打包卖给同行，则必须采购。

### 3.5 与前序方案的关系（重要）

```
12-08 方案                     SmartMOM 覆盖情况
─────────────────────────────────────────────────────────
Shelf.nu 模具台账        →   已覆盖（tooling 模块更强，含寿命预测）
四级库位（仓库/库区/货架/层位）→  部分覆盖（有位置字段，需确认层级深度）
QR 码标签 + 扫码领用      →  已覆盖（领用/归还事务）
自定义字段（冲次/项目/配件）→  已覆盖（tooling_policy 可扩展）
寿命阈值预警              →  已覆盖（三档 + 超出处置策略）
保养周期触发              →  部分覆盖（点检有效期；周期/冲次双触发需确认）
折旧计算                  →  未覆盖，需自研或走内置 ERP 资产模块
─────────────────────────────────────────────────────────
2.4G 声光标签寻物         →  ❌ 无关 MES，必须自研中间层
机台 PLC 锁定开机         →  ❌ 无关 MES，必须自研
```

**待确认项**：`mes_work_order_no` 预留字段（12-12 绑定表设计）能否与 SmartMOM 工单模型直接映射，需在 POC 阶段核对 SmartMOM 的工单表结构。

---

## 四、备选方案评估

### 4.1 Mes-Open/OpenMes（★230）

- 优势：星数是 SmartMOM 的 12 倍，2026-02-16 建仓但 12-17 仍在提交，活跃度好；AGPL-3.0；README 明确面向"woodworking, metal fabrication, **plastics** and assembly shops"。
- 劣势：**界面无中文**；无注塑专用工序/缺陷/设备类型建模；无模具寿命模块。
- 结论：若 SmartMOM POC 失败，这是第二顺位。但需评估汉化工作量。

### 4.2 SMEWebify/WebErpMesv2（★231）

- 优势：2021 年建仓，LGPL-3.0（比 AGPL 宽松），12-17 仍活跃；**明确面向模具车间**；工艺路线、BOM、车间跟踪、有限产能排产、质量管理齐全。
- 劣势：ERP+MES 一体，**系统偏重**；Laravel + React 技术栈；无注塑专用缺陷/设备建模。
- 结论：若工厂需要的是"报价到发票"全流程而非纯车间执行，选它。

### 4.3 DreamwayChan/aicraft-injection-molding-studio（★54）

- 定位：**零后端、纯静态、Local-First 的注塑工艺 HMI**。数据存浏览器 IndexedDB，支持 JSON 导出导入。
- 能力：科学注塑首件计算（物理模型）、A4 可打印开机参数单、25 种缺陷闭环优化、168 个商用塑料牌号、10 个快速预设。
- 依赖：核心计算走 AICraft 云端 API（`aicraft4injection.com`），免费 30 次试用。**试用后需付费**。
- 结论：**不能替代 MES**。可作为工艺工程师的桌面工具与 SmartMOM 并行使用——它解决"参数怎么调"，SmartMOM 解决"生产怎么管"。注意其工艺数据经第三方云端，需评估数据合规。

---

## 五、实施建议（POC 先行）

| 阶段 | 周期 | 内容 | 判定标准 |
|---|---|---|---|
| 1. 环境准备 | 第 1 周 | 准备一台服务器（Docker + Docker Compose 2.20+）；克隆仓库 | `docker compose up` 成功，8900 端口可访问 |
| 2. 注塑包验证 | 第 1–2 周 | 导入注塑行业包与 demo 数据；核对工序、设备类型、缺陷代码、KPI 是否符合本厂实际 | 工序与设备类型覆盖率 ≥ 80%，否则评估自定义工作量 |
| 3. 模具模块验证 | 第 2 周 | 用本厂 5–10 副真实模具数据测试领用/归还/送修、寿命分档、模次录入 | 寿命预警阈值可配、超寿命可禁止领用 |
| 4. 工单对接评估 | 第 3 周 | 核对 SmartMOM 工单表结构与 12-12 绑定表 `mes_work_order_no` 的映射关系 | 能给出字段级映射方案 |
| 5. 采集可行性 | 第 3–4 周 | 确认本厂注塑机支持的协议（注塑机常见 Modbus TCP / OPC UA / 厂商私有协议） | 至少 1 台机台能读到周期、模次、温度 |
| 6. 结论评审 | 第 4 周末 | 输出 POC 报告：可用性、缺口清单、自研工作量重估 | 决定上线 / 转备选 / 放弃 |

**POC 期间不要做的事**：不要改 SmartMOM 源码（AGPL 下改了就必须开源）；不要接生产数据库；不要开放到公网。

---

## 六、风险与待确认事项

| 风险 | 影响 | 建议 |
|---|---|---|
| SmartMOM 建仓仅 36 天，★18 | 生产环境稳定性未知 | **必须先 POC 4 周**，不要直接上线；要求商业方提供已落地案例（README 称"已在多家工厂落地"，需核实） |
| 模具寿命模块的"保养周期/冲次双触发"未确认 | 12-08 方案的核心需求之一 | POC 阶段逐项验证；不足则保留自研 |
| 库位层级深度未确认 | 12-08 方案要求"仓库→库区→货架→层位"四级 | 核对 SmartMOM 位置模型是否支持四级 |
| 折旧计算未见实现 | 12-08 方案要求按月自动算净值 | 评估走内置 ERP 资产模块，或保留自研 |
| AGPL 约束 | 若未来对外分发需付费 | 内部自用无风险；商业化前须采购授权 |
| AI 功能默认关闭且需外部 LLM | 若要用 AI 助手，需自备模型端点 | 评估是否需要；若需要，确认数据不出厂（本地部署模型） |
| 注塑机数据采集协议未知 | 决定能否自动采集模次 | 现场确认机台品牌与通讯能力；老旧机台可能只能人工报工 |
| aicraft 工艺 API 试用 30 次后收费 | 若采用该工艺工具，有持续成本 | 评估是否自建工艺参数库替代 |
| OpenMes / WebErpMesv2 均无注塑专用建模 | 备选方案同样需要自定义 | 把"注塑专用建模"作为 SmartMOM 的核心差异化优势 |

---

## 七、数据来源

**核验方式**：2026-12-18 通过 GitHub REST API（`api.github.com`）实时查询，字段取自 `stargazers_count`、`license.spdx_id`、`created_at`、`pushed_at`、`archived`、`fork`。

**仓库链接：**
- https://github.com/HoneyMeta/SmartMOM
- https://github.com/Mes-Open/OpenMes
- https://github.com/SMEWebify/WebErpMesv2
- https://github.com/DreamwayChan/aicraft-injection-molding-studio
- https://github.com/metaxk-company/free-mes
- https://github.com/ricefishtech/industry4.0-mes
- https://github.com/agentthink/Indu-mom

**核验的具体文件：**
- `HoneyMeta/SmartMOM`：`smartmom/packs/injection/pack.json`（注塑行业包定义）、`smartmom/packs/injection/demo.json`（注塑演示数据）、`smartmom/eam_ext/tooling.py`（模具台账模块）、`docs/getting-started.md`、`docs/configuration.md`、`COMMERCIAL-LICENSE.md`、`requirements.txt`、`docker-compose.yml`
- `Mes-Open/OpenMes`：`README.md`
- `DreamwayChan/aicraft-injection-molding-studio`：`README.md`

**说明**：本方案中所有 Star 数、许可证、提交时间均为 2026-12-18 查询结果，会随时间变化。标注"待确认""未确认"的条目必须在 POC 阶段逐项验证，不作为选型依据。
