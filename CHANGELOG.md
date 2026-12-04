# Changelog

## 0.5.32 — 2026-12-04

### Upgrading from public 0.5.27

Public 0.5.27 users receive the changes from 0.5.28 through 0.5.32 in one update. The accepted 0.5.31 candidate is the parent of this release.

- **0.5.28 · Handoff.** Keep the existing lead and accepted decisions. A research-only stage limits what the lead may do now; a continuing assignment still carries responsibility for the project. A one-off review grants only the requested review.
- **0.5.29 · Workspace.** Locate the authoritative project root and the user’s entry point before creating or moving a workspace. Check host-controlled paths and protect uncommitted, untracked and important ignored files. Verify what packaging and sync tools collect.
- **0.5.30 · Time.** State the start, estimated range and finish times for the stage and overall delivery. Report a likely miss promptly and report the variance at the original upper bound. Unless the owner specifies otherwise, allow at most 20% of the original upper duration as a buffer. At the first applicable hard stop, stop and review before resuming. Retries retain the original clocks. Report actual elapsed time even on early delivery.
- **0.5.31 · Delivery.** Define the intended use and tradeoffs, choose a feasible method, produce the result, check the delivered version against that use, and hand it over with its state and editable source or recovery path. Compare relevant prior work with current conditions before reusing a method. Apply these steps proportionately in solo and team work.
- **0.5.32 · Check the handoff.** Start timing with the first substantive reading and include review and handoff. Bound long calls where the host supports it and report any late return. At a decision point, check whether the conditions behind an earlier method still hold. If a generator breaks, test the recovery path through the output the user will actually use. Identify any required professional sign-off separately. Check available usage and documented model/tool capabilities before committing more resources.

Use the public ZIP for installation. Its 22 files are the 21 core Skill files plus the original MIT license at `team-leader/LICENSE`. The public manifest covers all 22.

### 从上一公开版 0.5.27 升级

从公开版 0.5.27 一次更新到 0.5.32，即可获得以下五版的变化。0.5.32 直接沿用已验收的 0.5.31 候选提交。

- **0.5.28 · 接任。** 接续现任负责人和已经确定的决定。若当前只获准调研，负责人在这个阶段做调研，持续委托的项目责任仍然有效。一次性审阅只按审阅范围执行。
- **0.5.29 · 目录规划。** 创建或迁移工作区前，先找到权威项目根和用户日常入口，核实宿主实际控制的路径。保护未提交、未跟踪及重要的已忽略文件，并检查打包和同步工具实际收集哪些目录。
- **0.5.30 · 估时与停点。** 开工说明阶段及整包的开始时间、预计用时与完成时间。判断可能超时时及时告知，到原上限仍未完成就报告偏差。除非用户另有约定，缓冲最多为原上限时长的 20%。先到的硬停点生效，停下复盘后再决定是否恢复。重试沿用原时钟，提前完成也交代实耗。
- **0.5.31 · 实质交付。** 明确用户要拿结果做什么和有哪些取舍，选择可行方法，制作成品，按实际用途核验交付版本，再交回结果、状态与可编辑源件或恢复路径。复用经验前先比对当前条件；单人和团队均按任务轻重落实。
- **0.5.32 · 核验实际交付。** 从首次实质阅读计时，复验和交回都算在内。长调用按宿主能力设限，返回晚了就报告实际时间。借用旧经验前，先看当时的条件今天是否成立。若生成器失效，就用保留的输入走一遍恢复路径，检查读者最终拿到的成品。项目要求专业签认时，单列签认人和状态。增加投入前核对可用额度及模型和工具的能力依据。

安装用公开 ZIP 共 22 个文件：21 个 Skill 核心文件，加上原版 MIT 许可全文 `team-leader/LICENSE`。公开清单校验全部 22 项。

### 從上一個公開版本 0.5.27 升級

從公開版 0.5.27 一次更新至 0.5.32，即可取得以下五版變更。0.5.32 直接承接已驗證的 0.5.31 候選提交。

- **0.5.28 · 接任。** 沿用現任負責人及已確定的決議。若目前僅獲准調研，負責人在此階段進行調研，長期委託的專案責任仍然有效。一次性審閱依該次委託的範圍執行。
- **0.5.29 · 目錄規劃。** 建立或遷移工作區前，先找出權威專案根目錄及使用者平時的入口，確認宿主實際控制的路徑。保護尚未提交、未追蹤及重要的已忽略檔案，並檢查打包與同步工具實際收集哪些目錄。
- **0.5.30 · 估時與停點。** 開工時說明階段與整體交付的開始時間、預估工時及完成時間。預判可能逾時便告知，到原上限仍未完成就說明差額。除非使用者另有約定，緩衝最多為原上限時長的 20%。以最先到達的硬停點為準，停下檢討後再決定是否繼續。重試沿用原時鐘，提早完成也要說明實耗。
- **0.5.31 · 實質交付。** 確認使用者取得成果後要做什麼及其取捨，選擇可行的方法，製作成品，依實際用途驗證交付版本，再交付成果、狀態與可編輯的原始檔或還原路徑。沿用過去的方法前先比對目前條件；個人與團隊皆依工作規模落實。
- **0.5.32 · 驗證實際交付。** 從首次實質閱讀開始計時，包含複驗及交付。長時間呼叫依宿主能力設限，逾時返回便說明實際時間。沿用過去的經驗前，先看當時的條件今天是否成立。若產生工具失效，就從保存的輸入實測還原流程，檢查讀者最後取得的成品。專案要求專業簽核時，另列簽核人與狀態。增加投入前核對可用額度及模型和工具的能力依據。

安裝用的公開 ZIP 共 22 個檔案，包含 21 個 Skill 核心檔案及 MIT 授權全文 `team-leader/LICENSE`。公開清單涵蓋全部 22 項。

## 0.5.27 — 2026-10-17

[v0.5.27](https://github.com/aidesign996/team-leader/releases/tag/team-leader-v0.5.27)

### 简体中文

#### 厘清方案制作与知识承接

**说明勘误（2026-10-17）：** 本次只更正 `main` 上 CHANGELOG 与 Release body 的验证范围表述；`team-leader-v0.5.27` 标签不移动，标签内的22个 Skill 公开文件及三项发行附件字节不变，仍与原始0.5.27发行一致。

本版区分持续的专业责任与某次方案的实际制作人，让授权范围内的本地专业设计、外部 Pro 候选和负责人局部制作都能接回同一项目，并让重要反馈和后续采用保持可追溯。

- 按实际授权选择本地专业设计、外部 Pro 候选后本地采用，或负责人制作范围明确的局部方案。复杂工作仍判断专业分工；MVP 完成不自动转移权限，负责人自审不替代独立验收。
- 重要反馈在本次修正或交回时更新正确原件与必要经验入口；暂时不能写回时，保留具体位置、责任和依赖。后续相关选择按情境查原案例、比较条件并影响实际动作；没有新知识时不重复造记录。
- 外部方案分别保留输入版本、实际读取范围、原始输出、本地采用和执行状态。负责人读过资料不等于外部工具已读，候选也不直接成为已采用合同。
- 保留用户已选的模型、预算和协作权限。三种制作方式不是固定的逐包审批流程；充分委托和仍有效的同范围授权继续复用。
- 旧项目从实际采用版本增量迁移，保留原岗位、在途任务、停止决定和有效经验；安装、项目采用、活跃任务接续与后续自然复用分别判定。

验证范围：维护方的独立审阅、94处相对链接与49处锚点检查、三组非盲本地连续文件情境，以及源码、公开包、安装结果一致性检查通过。文件情境由同一验收者顺序模拟多个写入者，不是真实并发或完整端到端团队运行。上述独立文件情境未实际调用外部 Pro/MCP，也未覆盖模型对照、自动压缩或长期自然业务；本维护轮另有已记录的外部读取与 Pro 方案生成/接回，但两类证据都不证明长期稳定触发、所有模型可靠或净额度节省。既有用户决定权、专业责任、审美质量与独立验收要求保留。

### 繁體中文

#### 釐清方案製作與知識承接

**說明勘誤（2026-10-17）：** 本次只更正 `main` 上 CHANGELOG 與 Release body 的驗證範圍表述；`team-leader-v0.5.27` 標籤不移動，標籤內的22個 Skill 公開檔案及三項發行附件位元組不變，仍與原始0.5.27發行一致。

本版區分持續的專業責任與某次方案的實際製作人，讓授權範圍內的本地專業設計、外部 Pro 候選和負責人局部製作都能接回同一專案，並讓重要回饋和後續採用保持可追溯。

- 依實際授權選擇本地專業設計、外部 Pro 候選後本地採用，或由負責人製作範圍明確的局部方案。複雜工作仍判斷專業分工；MVP 完成不會自動轉移權限，負責人自審不取代獨立驗收。
- 重要回饋在本次修正或交回時更新正確原件與必要經驗入口；暫時無法寫回時，保留具體位置、責任和依賴。後續相關選擇依情境查找原案例、比較條件並影響實際動作；沒有新知識時不重複建立記錄。
- 外部方案分別保留輸入版本、實際讀取範圍、原始輸出、本地採用和執行狀態。負責人讀過資料不等於外部工具已讀，候選也不會直接成為已採用合約。
- 保留使用者已選的模型、預算和協作權限。三種製作方式不是固定的逐包審批流程；充分委託和仍有效的同範圍授權繼續複用。
- 舊專案從實際採用版本增量遷移，保留原職責、進行中任務、停止決定和有效經驗；安裝、專案採用、活躍任務接續與後續自然複用分別判定。

驗證範圍：維護方的獨立審閱、94處相對連結與49處錨點檢查、三組非盲本地連續檔案情境，以及原始碼、公開套件、安裝結果一致性檢查通過。檔案情境由同一驗收者依序模擬多個寫入者，不是真實並行或完整端到端團隊運行。上述獨立檔案情境未實際呼叫外部 Pro/MCP，也未涵蓋模型對照、自動壓縮或長期自然業務；本維護輪另有已記錄的外部讀取與 Pro 方案生成/接回，但兩類證據都不證明長期穩定觸發、所有模型可靠或淨額度節省。既有使用者決定權、專業責任、美感品質與獨立驗收要求保留。

### English

#### Clear design production and knowledge continuity

**Release-note correction (2026-10-17):** This changes only the validation-scope wording in the CHANGELOG on `main` and in the Release body. The `team-leader-v0.5.27` tag does not move; the 22 public Skill files in the tag and all three release attachments remain byte-for-byte unchanged and still match the original 0.5.27 release.

This release separates continuing professional ownership from the producer of a particular design. Authorized local professional design, external Pro candidates with local adoption, and scoped lead-authored design can all return to the same project while important feedback and later adoption remain traceable.

- Select local professional design, an external Pro candidate followed by local adoption, or scoped lead-authored design according to actual authority. Complex work still requires an appropriate division of professional responsibility. Completing an MVP does not transfer authority, and the lead's self-review does not replace independent acceptance.
- Update the correct original and necessary experience entry when important feedback is repaired or handed back. If writeback is temporarily blocked, retain the exact destination, owner, and dependency. Later related choices retrieve the original case, compare conditions, and affect real action; no new knowledge means no duplicate record.
- Keep an external design's input version, actual reading coverage, original output, local adoption, and execution state separate. Material read by the lead is not automatically material read by the external tool, and a candidate is not an adopted contract.
- Preserve the user's selected model, budget, and collaboration authority. The three production arrangements are not a fixed package-by-package approval flow; sufficient delegation and still-valid authorization for the same scope continue to apply.
- Migrate existing projects incrementally from their actually adopted version, preserving existing roles, in-flight work, stop decisions, and valid experience. Installation, project adoption, active-task continuation, and later natural reuse remain separate facts.

Validation: the maintainer's independent review, checks of 94 relative links and 49 anchors, three non-blind local file-continuation scenarios, and source/public-package/installation consistency checks passed. The file scenarios used one reviewer to simulate multiple writers sequentially; they were not real concurrent or complete end-to-end team runs. Those independent file scenarios did not themselves invoke external Pro/MCP tools and did not cover model comparisons, automatic compaction, or long-term natural business use. Separate recorded maintenance work did include external reading and Pro proposal generation/handoff; neither evidence set establishes reliable long-term triggering, reliability across all models, or net usage savings. Existing user decision authority, professional ownership, visual quality, and independent acceptance requirements remain in place.

The public package contains 21 Skill files and the MIT license. Publishing this release does not automatically update installed Skills or adopt it in running projects; use the update instructions in the README and preserve custom changes, project records, accepted decisions, key originals, and unfinished work.

公开包包含21个 Skill 文件及MIT许可。发布新版不会自动更新已安装的 Skill，也不会让运行中的项目自动采用；请按README的更新说明操作，并保留自定义修改、项目记录、已确认决定、关键原件和未完成工作。

ZIP SHA-256: `22add96edbd72e88898697b0c666d2519ac5752c61d02bec46623dd6679470c8`

Manifest SHA-256: `c0ae2ec71f42c9c736c63fb62cbb32453a89ef98ef514aa84c14dc54debf2762`

## 0.5.26 — 2026-09-14

**Historical release / 历史版本：[v0.5.26](https://github.com/aidesign996/team-leader/releases/tag/team-leader-v0.5.26)**

### 简体中文

#### 明确记录归属，完善模型交接

本版沿用现有项目知识结构，让负责人能准确找到职责、当前工作和相关经验，并根据接手者的实际需要交代任务。

- 新项目使用明确的岗位卡和任务记录默认位置；已有项目保留原文件，通过准确入口关联。同一交付的补充、换模与返工继续原记录，避免重复建档。
- 经验按情境连接到原条目或稳定章节；有新证据时回原处更新，并保留来源、适用条件和反例。
- 所有模型共用项目AGENTS.md。负责人按任务、工具、已有上下文和实际结果补足关键输入，保留专业判断；不按模型名称机械规定提示长度，也不在精简说明时删除有效要求或参考图。
- 升级按实际采用版本增量迁移，保留项目特有要求、原工作继续点和写入归属，继续尊重暂停及待决定事项。

验证范围：独立审阅、三组非盲本地连续文件情境，以及源码、安装包与本机文件一致性检查通过。既有项目的本轮适用接续已经核对，其中有遗漏经复核提示后补齐；不宣称全程自主无遗漏。本轮没有实测Luna/Sol切换、长期触发可靠性或净额度节省。既有审美设计、专业分工、用户决定权和独立验收要求保留。

### 繁體中文

#### 明確記錄歸屬，完善模型交接

本版沿用既有專案知識結構，讓負責人能準確找到職責、當前工作與相關經驗，並依接手者的實際需要交代任務。

- 新專案使用明確的職責卡與任務記錄預設位置；既有專案保留原檔案，透過準確入口建立關聯。同一交付的補充、換模與返工持續寫回原記錄，避免重複建檔。
- 經驗依情境連到原條目或穩定章節；有新證據時回原處更新，保留來源、適用條件與反例。
- 所有模型共用專案AGENTS.md。負責人依任務、工具、已有上下文與實際結果補足關鍵輸入，保留專業判斷；不按模型名稱機械規定提示長度，也不在精簡說明時刪除有效要求或參考圖。
- 升級依實際採用版本增量遷移，保留專案特有要求、原工作接續點及寫入歸屬，繼續尊重暫停與待決定事項。

驗證範圍：獨立審閱、三組非盲本地連續檔案情境，以及原始碼、安裝包與本機檔案一致性檢查通過。既有專案的本輪適用接續已核對，其中有遺漏經複核提示後補齊；不宣稱全程自主無遺漏。本輪未實測Luna/Sol切換、長期觸發可靠性或淨額度節省。既有美感設計、專業分工、使用者決定權與獨立驗收要求保留。

### English

#### Stable project records and context-aware handoffs

This release builds on the existing project knowledge structure so leads can locate responsibilities, ongoing work, and relevant experience, then provide the inputs a recipient actually needs.

- New projects receive explicit defaults for role cards and work-package records. Existing projects retain their authoritative files with precise navigation. Additions, model changes, and repairs continue in the same record for the same deliverable.
- Situation-based experience entries link to their original text or stable sections. New evidence updates the original entry while preserving sources, conditions, and counterexamples.
- All models share one project AGENTS.md. Leads supplement decisive inputs based on the task, tools, available context, and observed results while preserving professional judgment. Model names do not dictate prompt length; shorter explanations must retain effective requirements and visual references.
- Upgrades apply the relevant changes from the project's actual adopted baseline, preserving project-specific obligations, continuation points, and write ownership, including pauses and pending decisions.

Validation: independent review, three non-blind local file-continuation scenarios, and source/package/installation consistency checks passed. Bounded adoption in existing projects was also checked; some omissions were repaired after follow-up, so this is not evidence of fully autonomous, omission-free adoption. This release did not test actual Luna/Sol switching, long-term trigger reliability, or net usage savings. Existing visual design, professional ownership, user decision authority, and independent acceptance requirements remain in place.

The public package contains 21 Skill files and the MIT license. Publishing this release does not automatically update installed Skills or adopt it in running projects; use the update instructions in the README and preserve custom changes, project records, accepted decisions, key originals, and unfinished work.

公开包包含21个 Skill 文件及MIT许可。发布新版不会自动更新已安装的 Skill，也不会让运行中的项目自动采用；请按README的更新说明操作，并保留自定义修改、项目记录、已确认决定、关键原件和未完成工作。

ZIP SHA-256: `0d1a93abf9df049c2927cbb58d6dd30f1b4df7937abc971dd6b2b04351d7a3e8`

Manifest SHA-256: `b75754984e18a9854543fc87276968b64bb578edb66906f24bec3f2903b4b7a1`

## 0.5.25 — 2026-09-14

**Historical release / 历史版本：[v0.5.25](https://github.com/aidesign996/team-leader/releases/tag/team-leader-v0.5.25)**

### 简体中文

本版完善按阶段分工、模型选择和用量经验，让负责人在保持目标与质量标准的前提下管理完成任务的总投入。

- 新任务选型先核对相关官方能力与当前宿主可用性，排除明确不支持的路线；区分未知、不可用与质量尚待验证。
- 用户授权采用经济路线后，适合的工作从 Luna 的最高支持档开始，目前为 `gpt-5.6-luna / max`。根据证据选择足够的 Sol 或更高模型，不必逐级试遍；已有明确模型选择保持有效。
- 调档依据实际产物、检查及返工原因，先排查需求、资料、权限和工具等问题，不把一次失误自动判成模型不足。
- 区分完整可见团队与本轮启用岗位。普通候选方案通常由产品岗自查、负责人审阅；有具体需要才提前调验收岗，正式交付的独立验收保留。
- 每个可交付工作包记录可取得的用量、配置、结果和返工，把可复用条件纳入原经验入口，支持后续预算和分配判断。
- 在任务和阶段边界判断上下文相关性、复用有效信息；整理摘要不等于真正压缩，实际压缩须有宿主支持、完成证据及接续检查。

验证范围：通过独立角色的六个文件情境及语义检查、本机包与安装一致性检查，并核对五个既有项目负责人的适用迁移。文件情境为非盲检查，未执行其中示例模型调度或压缩。尚无跨模型质量对照、连续预算预测准确率或净节省比例结论。账号额度变化是共享读数，不能冒称单任务精确费用。Astra 仍是本技能的主要设计和验证目标，经济选择不降低既定质量标准。

### 繁體中文

本版完善按階段分工、模型選擇和用量經驗，讓負責人在維持目標與品質標準的前提下管理完成任務的總投入。

- 新任務選型先核對相關官方能力與目前宿主可用性，排除明確不支援的路線；區分未知、不可用與品質尚待驗證。
- 使用者授權採用經濟路線後，合適的工作從 Luna 的最高支援檔開始，目前為 `gpt-5.6-luna / max`。依證據選擇足夠的 Sol 或更高模型，不必逐級試遍；既有明確模型選擇保持有效。
- 調檔依據實際產物、檢查及返工原因，先排查需求、資料、權限和工具等問題，不把一次失誤自動判成模型不足。
- 區分完整可見團隊與本輪啟用崗位。一般候選方案通常由產品崗自查、負責人審閱；有具體需要才提前調驗收崗，正式交付的獨立驗收保留。
- 每個可交付工作包記錄可取得的用量、配置、結果和返工，把可複用條件納入原經驗入口，支援後續預算和分配判斷。
- 在任務和階段邊界判斷上下文相關性、複用有效資訊；整理摘要不等於真正壓縮，實際壓縮須有宿主支援、完成證據及接續檢查。

驗證範圍：通過獨立角色的六個文件情境及語義檢查、本機套件與安裝一致性檢查，並核對五個既有專案負責人的適用遷移。文件情境為非盲檢查，未執行其中範例模型調度或壓縮。尚無跨模型品質對照、連續預算預測準確率或淨節省比例結論。帳號額度變化是共享讀數，不能冒稱單任務精確費用。Astra 仍是本技能的主要設計和驗證目標，經濟選擇不降低既定品質標準。

### English

This version improves task-stage staffing, model selection, and usage-based experience so the lead can manage total completion cost while preserving the owner's goals and quality standards.

- Check relevant official capabilities and current host availability before selecting a route for new work. Exclude explicitly unsupported routes; distinguish unknown support, unavailable access, and unverified quality.
- When the user authorizes the economical route, start suitable work with Luna at its highest supported effort, currently `gpt-5.6-luna / max`. Evidence can justify choosing an adequate Sol or higher model directly; trying every tier is unnecessary. Preserve explicit model selections.
- Base changes on artifacts, checks, and rework evidence. First distinguish requirements, data, permission, and tool problems from plausible model limitations; one mistake does not automatically justify an upgrade.
- Separate the complete visible team from the roles activated for each task. Ordinary design candidates normally receive product self-checks and lead review. Involve acceptance early when there is a concrete need, and retain independent acceptance for formal delivery.
- Record available usage, configurations, outcomes, and rework for each deliverable work package. Add reusable conditions to the existing experience entry to support later budgeting and allocation.
- Assess context relevance at task and stage boundaries and reuse valid information. A handoff summary is not actual compaction; compaction requires host support, completion evidence, and a continuity check.

Validation: an independent role completed six document scenarios and semantic checks; local package and installation consistency and applicable migration by five existing project leads were checked. The scenarios were non-blind and did not execute their illustrative model dispatches or compaction. Cross-model quality, sustained forecast accuracy, and net savings have not been established. Account allowance changes are shared readings, not exact per-task charges. Astra remains the primary design and validation target; economical choices do not lower agreed quality standards.

The public package contains 21 Skill files and the MIT license. Publishing this release does not automatically update installed Skills or adopt it in running projects; use the update instructions in the README and preserve custom changes, project records, accepted decisions, key originals, and unfinished work.

公开包包含21个 Skill 文件及MIT许可。发布新版不会自动更新已安装的 Skill，也不会让运行中的项目自动采用；请按README的更新说明操作，并保留自定义修改、项目记录、已确认决定、关键原件和未完成工作。

ZIP SHA-256: `8843310f2e4237d914fd15f293400582b254b435e50514872ee63aa961f655f4`

Manifest SHA-256: `6f95e22da193173f7ab72cc0eea9aeeda4a24490977809fb9a92a1d73fd650d2`

## 0.5.24 — 2026-09-11

**Historical release / 历史版本：[v0.5.24](https://github.com/aidesign996/team-leader/releases/tag/team-leader-v0.5.24)**

### What changed / 变化与使用影响

- Recover the actual unfinished task, keeping completed, paused, and active work distinct. Resume authorized work after an interruption. 认准当前未完任务，插入问答后接回继续点，不把历史问题当成新请求。
- Bring case conditions and reasons into real choices, handoffs, and result checks. Let actual results refine the original experience. 经验进入实际决定，无新收获不重复记录。
- Resolve major open design choices using a concrete proposal and the actual decision authority. Reuse existing authorization; ordinary fixes do not need repeated approval. 重大未决整体选择先形成可审阅方案，充分委托内可自主决定，普通修正继续执行。
- Reconsider the complete result when successive local fixes undermine it. Reuse valid context and unchanged checks while retaining meaningful acceptance. 累计修改后回看整体，复用有效上下文与检查，不以局部通过代替交付。

The existing knowledge structure is preserved. Seven of 21 core Skill files changed; the public package adds the MIT license. No new runtime dependency or automatic model-setting change is introduced.

保留原知识架构，21个核心文件中7个变化，公开包另含MIT许可。没有新增运行依赖，也不会自动改变模型或思考强度。

### Upgrade / 升级

Back up custom changes and update the complete package. Have the existing lead read the changes and reconcile affected project rules, responsibilities, and references. Active affected roles adopt at a safe boundary; idle roles can adopt when work resumes. Preserve completed, paused, and unfinished work. Replacing files on disk does not update every running task automatically.

备份自定义修改，更新完整包，再让原负责人实读新版、有界迁移受影响的规则、职责和引用。在途受影响岗位安全接续，闲岗下次工作时采用。保留已完成、暂停和未完状态；磁盘更新不等于所有运行中任务自动获知。

### Verification / 验证范围

The maintainer independently reviewed the corrected candidate, checked four file-based scenarios and package/install equality, and confirmed bounded adoption by five project leads. These were non-blind synthetic scenarios, not long-term real-world or model-comparison experiments. Browser visuals and clicks were not verified in the Skill validation. Long-term omission prevention and net quota savings remain unproven.

维护方已独立审阅修后候选，检查四组实际文件情境、包与安装一致性，并核对五位原负责人的适用采用。情境为非盲合成输入；Skill验证未覆盖浏览器视觉与点击，不证明长期防遗漏或净额度收益。说明页新增经验图属于本次发布材料，不改受验Skill字节。

ZIP SHA-256: `1175f0e13fb18985911731161499aaf8a5aecd78b2e8adea6dbf8a90e3628c72`

Manifest SHA-256: `05978c9941ec8cf0ad81bd3dbb53f4a05f40b579a8c1c0927575183fe643fa63`

## 0.5.23 — 2026-09-10

**Historical release / 历史版本：[v0.5.23](https://github.com/aidesign996/team-leader/releases/tag/team-leader-v0.5.23)**

This release includes the changes developed in 0.5.19–0.5.23 since the previous public release, 0.5.18.

### What changed / 变化与使用影响

- Start from the user's overall goal and core choices, then the role's contribution. Responsibility for delivery does not grant authority to redefine success. 岗位贡献服务用户目标，不把交付责任误写成目标决策权。
- Effective requirements must be carried out within their scope and remain recoverable. Optional methods and cases are selected for their value to the current goal. 明确要求不能因为“以后没用”而丢掉；案例经验则允许调整。
- Retrieve experience by the meaning of the problem, compare conditions and reasons, and refine the original case from actual results. Correct current work when needed. 按问题含义查找经验、比较条件，结果同时用于改好当前工作与修订经验。
- When automatic effort allocation is authorized, high is the usual lead starting point rather than the old xhigh default. User-selected settings still take priority. Judge the complete result and key risks; reuse sound evidence for unchanged, similar low-risk details. 投入与验证按实际成果和风险安排。
- Keep current work continuous during bounded recovery and adoption. Installing or reading a new version is not itself project adoption or completed business work. 接续保留有效约定、成果和未完成任务。

### Upgrade / 升级

Back up the old package and custom changes, update the complete Skill, and check the installed version. The existing lead should read relevant changes, reconcile affected project instructions, preserve goals and unfinished work, and continue. No model switch or new runtime dependency is required.

备份旧包与自定义修改后更新完整技能；由原负责人比较适用变化、保留目标及有效要求，并继续原来的工作。公开发行不会自动更新所有本地安装或项目。

### Verification / 验证范围

The frozen public package contains 21 Skill files plus MIT LICENSE. The publisher checks equality with the ZIP and manifest. The maintainer checked four file-based scenarios and adoption by five project leads, including two cases completed after reminders. These checks do not establish blind real-world success, autonomous omission-free behavior, long-term gains, or overall quota savings.

维护方的文件情境和五项目接续证据有上述边界；历史案例继续按当时版本与范围说明。三篇实践文章现整合为一篇综合设计文章，并保留教学情境与实际取材的区别。

ZIP SHA-256: `8035ef4f8c08b2a52995a1a83d2171dbe9fed511877051e1ff901cfe124ff027`

Manifest SHA-256: `a1e9950fd4e1abc8150102ca066fa827ee61a4f2b24ddc127251ae8949dbd966`

## 0.5.18 — 2026-09-09

**Historical release / 历史发行：[v0.5.18](https://github.com/aidesign996/team-leader/releases/tag/team-leader-v0.5.18)**

### What changed

- Proactively route work to an appropriate existing visible professional owner, including another project's lead. Keep the initiating lead responsible for the overall goal, coordination, and delivery.
- Distinguish suitable solo delivery from complete visible team mode. When a new team is necessary and authorized, establish its complete visible arrangement once and activate only relevant roles. The previous default hidden professional-supplement branch is removed.
- Align recovery instructions and templates with these rules. Preserve design exploration, faithful implementation, non-software outcome review, permissions, user-selected settings, project knowledge, and unfinished work.

### 使用影响

已有合适的专业负责人时，应主动交给他承接，而不是由发起负责人自行包办。跨项目取材和负责人直接沟通的用法保持适用，但需要真实通信能力、访问权限和可找到的目标负责人。简单且适合单人的任务可以完整交付；需要新团队时，按授权建立完整可见职责安排，不用默认的后台专业补充代替。

### Upgrade / 升级要求

Back up the old Skill and custom changes, update the complete package, and verify the installed version. Have the original lead compare relevant changes, preserve existing project records, authority and work in progress, migrate affected instructions, then continue the original task. No model switch or new runtime dependency is required. Updating a web page or installing the Skill does not establish adoption in every project.

先备份旧包和自定义修改，更新完整文件夹并核对本地版本，再让原负责人读取新版、比较并迁移适用规则，保留目标、资料、有效决定和继续点。网页更新不会自动更新本地 Skill；项目采用需实际接续。

### Verification / 验证范围

The maintainer completed basic validation, 67 relative-link checks, an independent reading with 10 categories of semantic counterexamples, five isolated installer checks, and local installation. The publisher separately checks source, ZIP, manifest, and installed-file equality. There are 21 Skill files, seven changed in this release, plus the public MIT license.

这些检查不证明所有项目已采用、自动建队成功率、长期自主效果、最大性能或额度收益。历史文章中的旧版本案例保留原验证范围。

ZIP SHA-256: `23af6046bbd48de6f120de9a04525ac663bae68b9bd82b7571671975b9f27c4a`

Manifest SHA-256: `d0948aff129a12a01587542c27218bba0d91c4c6063f67df9644b30288553e6a`

## 0.5.17 — 2026-09-09

Research, assessments, reports, and ongoing services can use the same six responsibilities, mapped to the deliverable. Routine work reuses adopted methods instead of restarting method design for every request.

Review of a knowledge deliverable now explicitly checks what its intended reader can understand, judge, or do, including the decisive reasons and limits. Source accuracy, chapter coverage, and formatting support this use check; they do not replace it.

Existing design exploration and faithful implementation, complete-team setup with task-specific activation, permissions, project-scoped experience, and continuation remain in place. No runtime dependency or model switch is added.

### Verification and limits

The maintainer reports independent semantic review across 12 cases and two isolated forward-delivery rounds. The publisher verified the exact 22-file source package, ZIP, manifest, and installed 21 Skill files. The package includes the MIT license. These checks do not establish long-term autonomous coordination, adoption in every project, quota savings, or maximum model performance. No Astra/Sol switch comparison was performed.

### 中文说明

本版把六类职责明确映射到研究、评审、报告和持续服务；日常成果复用已采用的方法。验收关注读者能否形成所需的认识、判断或行动，资料和格式检查为用途验证提供支持。已有权限、建队与按需激活、经验范围和原任务接续保持不变。

升级时备份旧包和自定义修改，安装完整文件夹，再让原负责人读取新版并迁移适用差异。保留项目目标、有效决定、在途任务和继续点；安装并不等于所有项目已经采用。

ZIP SHA-256: `836c3e6a1cd1215bde5d76b62141c004113d64762e1fe0e4a5418c750d81a956`

Manifest SHA-256: `9abade64ad3b47753d5703fe1850c23506d32cb582b98230dadd355ca0311504`

## 0.5.16 — 2026-09-07

Team Leader now has a dedicated public repository. This release contains the same 22-file MIT package previously published in ai-practice; no Skill behavior changes are introduced by this move.

In 0.5.16, choosing and authorizing team mode establishes six responsibilities, then activates the roles needed for each task. Solo work and existing teams remain supported. Package integrity and clean-directory extraction have been checked; broader outcome and usage-saving claims remain unverified.

English, Traditional Chinese and Simplified Chinese introductions share one public feedback discussion. Existing ai-practice download links remain available. Future public Team Leader source and releases will be maintained here.

[Previous publication](https://github.com/aidesign996/ai-practice/releases/tag/team-leader-v0.5.16) · [Feedback](https://github.com/aidesign996/ai-practice/discussions/1)
