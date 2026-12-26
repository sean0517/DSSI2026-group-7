# Project Context

這份文件保存本組專案脈絡、教師設定的預設值與學生已確認的偏好。除明列的預設值外，未填項目不代表已確認；AI 應詢問當前任務需要的資訊。

## Repository Context

學生先自行建立小組 repo，再於 VS Code clone 並開啟，把完整工作包內容放在 repo 根目錄。正式學生產出前核對設定；AI 可唯讀檢查與提供說明，stage、commit、push、pull／sync 由學生親自操作。此空白範本不代表學生已經建好 repo；教師維護範本時不代填學生的 URL 或狀態。

| Field | Details |
| --- | --- |
| Remote repository | https://github.com/sean0517/DSSI2026-group-7.git（唯讀核對 `git remote -v`，2026-10-13） |
| Target branch | main |
| Setup status | repo 根目錄為 `DSSI2026-group-7/`，工作包位於子資料夾 `econ-5166-student-kit/`；VS Code 開啟的是 repo 根目錄 |
| Last push verification | 2026-10-13：`git fetch` 後 `origin/main` 最新為 `df531dc`（黃敬翔），`git branch -r --contains df531dc` 確認遠端包含；本地與遠端一致 |

## Research Question

- **目前方向（學生於 2026-12-01 確認）**：放棄駕駛風格分群，改為只做預測。預測時點在排位賽結束後、正賽開跑前，只用賽前已知資訊預測每位車手的正賽完賽名次（第 1 到 20 名，`positionOrder`）。方法依組員簡報〈F1 名次預測模型〉。
- **改變原因（學生於 2026-12-03 補充）**：前期比較基本版、加入車手群及加入車隊群的前三名預測，分群帶來的改善有限且各指標未呈現一致優勢，因此決定移除分群、聚焦預測。先前亦記錄教授要求提高預測難度，本組將目標擴大為全場名次，形成 [refined proposal](report/proposal_refined.md) 的新方向。
- **提案版本**：[原 proposal](report/proposal.md) 保存前三名分類與分群的設計；[refined proposal](report/proposal_refined.md) 為 2026-12-01 依學生要求另寫、2026-12-03 補充動機的名次預測版，沿用六節格式與七模型、兩基準的逐年回測設計。
- **待完成與核對**：2026-12-06 已依 refined proposal 修正 [f1_rank_prediction.ipynb](finding/f1_rank_prediction.ipynb) 與 [f1_sunday_drivers.ipynb](finding/f1_sunday_drivers.ipynb)（排除事後實際天氣、同分改依起跑位置與固定 ID）並重新執行；Lasso 與基準線結果不變，樹模型比較不穩定，另補完賽狀態、名次區段與各年保留變數分析。2026-12-15 在 f1_rank_prediction.ipynb 新增依賽前車隊強弱分組的誤差分析（表 12–14、圖 5）。提案及期末繳交版本仍待組內審閱；processed／raw 說明文件、遙測欄位核對仍待完成。

## Team

**每組預設 3–4 位學生（教師預設）**，以學生已確認的實際名單為準。AI 在學生開始使用時，主動確認全組成員姓名、各自已確認的實際工作，以及目前對話的學生是哪位。先沿用對話或本文件中已確認的資訊，只補問缺少的部分，不只是留下待填。尚未分配的工作由組員決定，未確認的欄位保留「待確認」。已確認的人數不同時依實際名單記錄，不為符合預設補造或刪除成員。

AI 只整理學生提供或明確確認的姓名與工作，不自行指派 PM／DE／DA，也不從 Git 作者、電腦帳號、檔名、範本示例或檔案提供者推定作者或責任；保留有依據的既有作者，不自動改成本次提供檔案的學生。等待回答時可先進行不依賴歸屬的檢查或討論。保留下列既有欄位，按已確認名單一人一列；尚無名單時保持空表，不先填入 3 或 4 位假成員。`Role` 記錄學生提供的角色與實際工作，確認姓名與工作不需額外要求學號或 GitHub 帳號。

目前對話的學生：林丞翊（2026-12-15 本人確認；依本次對話更新，不自動沿用上一次的對話者）。

| Name | Student ID | GitHub Account | Role |
| --- | --- | --- | --- |
| 黃敬翔 | r14546021 | sean0517 | Project manager (PM) |
| 蔡昇諺 | B12303146 | ky5900042-byte | Data analyst (DA) |
| 黃欣予 | B11610053 | xinyuhuang0615 | Data engineer (DE) |
| 林丞翊 | B12303006 | ericlin218 | Data analyst (DA) |


## Student Preferences

- Tool / artifact format: Python／Jupyter Notebook（依現有 `data/code/` 與 `finding/` 的 notebook，2026-12-01 學生同意記錄）
- Report language: 繁體中文（台灣用語，zh-TW；教師預設，學生明確指定其他語言時優先沿用）
- Other explicit preferences: 尚未提供

## AI Agent Context

依 `AGENTS.md` 的 `Model and Agent Selection`，記錄每位已確認學生目前使用的 AI 工具、模型與選用入口。同組成員可以使用不同模型；不要將前一位學生或教師的設定當作全組預設。姓名確認後按學生一人一列，換工具或模型時更新該列；尚無學生資訊時保持空表。

`Model` 保留學生提供或目前執行環境可靠顯示的名稱；只知道工具或模型家族時註明「完整型號未確認」，不自行猜版本。`Source` 記錄「學生本次提供」或「目前執行環境」等實際依據。先確認選用入口即可，不為填滿模型版本而打斷工作。

| Student | AI tool / client | Model | Agent entrypoint | Source |
| --- | --- | --- | --- | --- |
| 黃敬翔 | Claude Code（VS Code 擴充功能） | Claude Opus 5.5（`claude-opus-5-5`） | `CLAUDE.md`（匯入 `AGENTS.md`） | 目前執行環境（2026-12-06） |
| 林丞翊 | Claude Code（Claude 桌面 app 的 Code 分頁） | Claude Opus 5.5（`claude-opus-5-5`） | `CLAUDE.md`（匯入 `AGENTS.md`） | 目前執行環境（2026-12-01） |
| 蔡昇諺 | Codex 桌面 app | GPT-6（完整型號未確認） | `AGENTS.md` | 身分沿用對話確認，client 與模型家族依本次執行環境（2026-12-03） |

## Data and Current Focus

| Field | Details |
| --- | --- |
| Data sources / documentation | Ergast F1 原始資料（[data/raw/](data/raw/)，尚無 raw 說明文件）；組員建立的建模大表 [data/processed/f1_final.csv](data/processed/f1_final.csv)（由 [build_final_table.ipynb](data/code/build_final_table.ipynb) 產生，尚無 processed 說明文件）。名次預測用的訓練／測試檔見下方 Data Artifacts |
| Unit of observation | 一位車手在一場正賽（主鍵 `raceId`、`driverId`，不含衝刺賽）；2018–2024 年，149 場、2,979 筆 |
| Current task / target variables | 正賽完賽名次預測，目標變數 `positionOrder`（1 到該場出賽人數）。2018–2020 年為訓練資料，2021–2024 年逐年滾動測試（某年測完後才併入下一次訓練）；分析見 [finding/f1_rank_prediction.ipynb](finding/f1_rank_prediction.ipynb) |
| Assignment constraints | 特徵只能使用排位賽結束、正賽開跑前已知的資訊；stage、commit、push 由學生在 VS Code 自行操作 |

## Data Artifacts

資料建立或核對後，由 AI 依 [資料銜接規則](FINDING-RULES.md#資料銜接與檔案驗證) 填入實際紀錄，一個資料檔一列。尚無資料時保持空表，不把範例當成已完成結果。

| Dataset | Role | Data file | Documentation | Processing notebook | Verification | SHA-256 |
| --- | --- | --- | --- | --- | --- | --- |
| F1 正賽主表（2011–2024，286 場、5,980 筆；一列 = 車手 × 正賽，主鍵 `raceId`、`driverId`；18 欄，含 `podium`、比賽當時天氣與 `style_cluster` 佔位欄） | analysis（上游中間表：供 `f1_final.csv` 與隊友對決表使用） | [data/processed/f1_master.csv](data/processed/f1_master.csv) | pending（尚無 processed 說明文件；欄位定義見處理 notebook） | [data/code/build_master.ipynb](data/code/build_master.ipynb) | 2026-12-15 唯讀核對已提交的檔案：5,980 筆、18 欄，主鍵無重複，年份 2011–2024；`style_cluster` 全部缺值；天氣欄 98.6% 有值；SHA-256 與 [build_teammate_table.ipynb](data/code/build_teammate_table.ipynb) 鎖定的值相同。限制：處理 notebook 存的輸出寫到專案外的路徑，且天氣查詢那格顯示 0／286 場成功，和檔案內容不符，表示存檔的輸出不是產生這份檔案的那一次執行；未在本專案重新執行 | `d2d301be59f84cd7bf6f07b55304f4301e6206972c33dc4f026b5c6ce338ae83` |
| F1 建模大表（2018–2024，149 場、2,979 筆；一列 = 車手 × 正賽，主鍵 `raceId`、`driverId`；44 欄，含 35 個賽前特徵、比賽當時天氣、`style_cluster` 佔位欄與 `podium`） | analysis（上游中間表：供名次預測訓練／測試檔使用） | [data/processed/f1_final.csv](data/processed/f1_final.csv) | pending（尚無 processed 說明文件；欄位規則見處理 notebook） | [data/code/build_final_table.ipynb](data/code/build_final_table.ipynb) | 2026-12-15 唯讀核對已提交的檔案：2,979 筆、44 欄，主鍵無重複，年份 2018–2024；主鍵集合與 `f1_master.csv` 2018 年以後的 2,979 筆完全相同；`style_cluster` 全部缺值；SHA-256 與 [build_rank_table.ipynb](data/code/build_rank_table.ipynb) 鎖定的值相同。`lap_time_mean`、`lap_time_sd` 在本表重新定義（以中位數百分比計），與 `f1_master.csv` 同名欄位數值不同。限制：處理 notebook 需要 `f1tel_out/` 遙測資料與 `build_master_2.ipynb`，兩者都不在 repo 中，無法在本專案重現；存檔的輸出寫到專案外的路徑；未重新執行 | `9bd90550c2debd5f8af6796b3d6ec17e46e2f150b74377c8346eaf9419f349c9` |
| F1 名次預測訓練檔（2018–2020，59 場、1,180 筆；一列 = 車手 × 正賽，主鍵 `raceId`、`driverId`；目標 `positionOrder`） | train | [data/processed/f1_rank_train.csv](data/processed/f1_rank_train.csv) | 尚無獨立 processed 說明文件；欄位與規則見處理 notebook README | [data/code/build_rank_table.ipynb](data/code/build_rank_table.ipynb) | 2026-11-28 執行：與 `results.csv` 合併 2,979 筆全部接上且列數不變；每場名次為 1 到出賽人數的連續整數；與測試檔沒有共同比賽；寫入後重新讀取，列數、欄位、數值一致；刪除後重跑一次，hash 相同。限制：上游 `f1_final.csv` 已登記（2026-12-15），但仍沒有 processed 說明文件 | `f2ff365ec23cfe2a5e4c8d265bc512ac25fde90e30f8c930547eb3a4249df832` |
| F1 名次預測測試檔（2021–2024，90 場、1,799 筆；滾動式測試年，某年測完後才併入下一次訓練） | test | [data/processed/f1_rank_test.csv](data/processed/f1_rank_test.csv) | 同上 | [data/code/build_rank_table.ipynb](data/code/build_rank_table.ipynb) | 同上（2026-11-28），並已由 [finding/f1_rank_prediction.ipynb](finding/f1_rank_prediction.ipynb) 以此 hash 讀取 | `ac935b09a00776622e4b971510497b1302c1226e7ff68ee2ebd76ffbb5775963` |
| F1 隊友對決表（2011–2024，286 場、5,980 筆；一列 = 車手 × 正賽並配對同隊隊友；`h2h_valid` = 兩人都沒有機械退賽，共 2,433 場有效對決；`beat_teammate` = 名次較前） | analysis | [data/processed/f1_teammate_h2h.csv](data/processed/f1_teammate_h2h.csv) | pending（尚無 processed 說明文件；欄位與退賽分類規則見處理 notebook） | [data/code/build_teammate_table.ipynb](data/code/build_teammate_table.ipynb) | 2026-12-02 執行：輸入檔以 SHA-256 綁定；以獨占模式寫出後重新讀取，欄位、列數、數值一致；並由 [finding/f1_driver_ability.ipynb](finding/f1_driver_ability.ipynb)、[finding/f1_sunday_drivers.ipynb](finding/f1_sunday_drivers.ipynb) 以此 hash 讀取。限制：上游 `f1_master.csv` 尚未登記 | `9ba70f14add929eccc2ac291c0154f9ef335b2a4d880b21810f63bd91b34f07e` |
| F1 逐站積分表（2020–2024，2,139 筆；一列 = 車手 × 分站，含正賽與衝刺賽積分及累計積分） | analysis | [data/processed/f1_season_points.csv](data/processed/f1_season_points.csv) | pending（尚無 processed 說明文件） | [data/code/build_season_table.ipynb](data/code/build_season_table.ipynb) | 2026-12-02 執行：累計積分與 `driver_standings.csv` 2,139 筆全部一致；以獨占模式寫出後重新讀取，欄位、列數、數值一致；並由 [finding/f1_title_simulation.ipynb](finding/f1_title_simulation.ipynb) 以此 hash 讀取 | `f21a20381c4e007477e3b93403361cfad2283ad38c656b4a9adeb872f5be596c` |

路徑與連結相對於本專案根目錄。Role 記錄 raw／analysis／train／test 或已確認用途；Verification 說明實際執行的檢查、日期與限制，未完成時明列 pending／failed。SHA-256 由實際檔案計算。外部整理檔沒有產生程式可記 not available；原始來源可記 not applicable (source)。

## Key Contributions

**課程原則：所有 contribution 都必須由學生在 VS Code 自行 commit 並 push。** 各成員隨成果更新下表，每項貢獻一列，記錄誰、做了什麼，以及實際包含該成果的 commit 連結或 SHA。AI 可整理待提交紀錄，在學生操作後唯讀核對再回填。程式、資料處理、文件、提案及專案紀錄的修改都適用；外部成果須有已 commit 的說明或連結紀錄可追溯。

尚未 commit 的工作標示「待提交」，已有 reference 但尚未核對者標示「待核對」；兩者均不視為完成貢獻紀錄。檔案連結不能取代 commit reference。不要以 commit 次數或程式行數替代成果評估。

已核對的本地 commit 不等於已 push；在 reference 後註明「推送待核對」或經證實的「待 push」，遠端目標分支包含該 commit 的證據核對完成後才記「已推送並核對」。學生自行回報但未核對時註明來源。貢獻表回填後，由學生在下一次 commit／push 納入；reference 指向先前的成果 commit，不要求填該表更新自身的未來 hash。

姓名與貢獻歸屬須由學生提供或確認；資訊缺少時先詢問，未回答前保留待填，不以 commit 作者直接認定實際負責人。commit 用來核對成果紀錄，不取代學生確認的分工。

| Name | Contribution | Commit reference |
| --- | --- | --- |
| 黃敬翔 | 重寫提案第 1 節（研究問題、動機、資料來源、方法）與第 5 節預期限制；新增 `references/` 9 篇 F1 文獻筆記與參考文獻清單；撰寫 2026-10-08 週會紀錄草稿與給 DA、DE 的檢查意見 | [`df531dc`](https://github.com/sean0517/DSSI2026-group-7/commit/df531dc) — 已推送並核對（2026-10-13） |
| 黃敬翔 | 建立提案初稿、填入組員分工、研究問題改為名次預測並加入氣候特徵 | [`005b7ae`](https://github.com/sean0517/DSSI2026-group-7/commit/005b7ae)、[`3122305`](https://github.com/sean0517/DSSI2026-group-7/commit/3122305) — 已推送並核對（2026-10-13） |
| 黃欣予 | 待本人確認（會議紀錄分工：第 2 節 raw data 下載與各表範例圖） | `cfd2a09`、`b8c26fc`、`281662c` 在 `origin/main`，歸屬待本人確認 |
| 林丞翊 | 撰寫研究方法第一階段（車手-賽季五組駕駛風格特徵、K-means 分群與避免資料洩漏的設計），補上研究問題二；第 3 節新增欄位定義、範例表與來源表；第 4 節新增預期主要結果 | [`66c23f5`](https://github.com/sean0517/DSSI2026-group-7/commit/66c23f5) — 已推送並核對（2026-10-17） |
| 林丞翊 | 修改研究方法第二階段：目標改為前三名預測，進站與單圈特徵改以該車手前 5 場平均計算，確保只用賽前資訊 | [`3d35a5a`](https://github.com/sean0517/DSSI2026-group-7/commit/3d35a5a) — 已推送並核對（2026-10-17） |
| 林丞翊 | 依 PM 10-13 檢查意見修改第 3、4 節（`style_cluster_prev`、編碼規則、假說修正）；定稿第一階段方法（5 場門檻、特徵全部減隊友、分群只用 2011–2021 年估計、公式）；以拆解法加入車隊風格，第二階段以車隊策略傾向取代 `n_pit_stops` 並補 logistic regression 公式 | [`c7538ae`](https://github.com/sean0517/DSSI2026-group-7/commit/c7538ae) — 已推送並核對（2026-10-17） |
| 林丞翊 | 依組員簡報〈F1 名次預測模型〉建立名次預測資料表（`build_rank_table.ipynb`，產生 `f1_rank_train.csv`、`f1_rank_test.csv`）並執行預測分析（`f1_rank_prediction.ipynb`：2 個基準線、7 個模型、2021–2024 滾動測試） | [`27d161d`](https://github.com/sean0517/DSSI2026-group-7/commit/27d161d) — 已推送並核對（2026-12-01） |
| 林丞翊 | 更新 `PROJECT.md`：登記名次預測訓練／測試檔；記錄放棄分群、改做名次預測的方向；填寫目前資料與任務、工具偏好與 AI Agent Context | [`27d161d`](https://github.com/sean0517/DSSI2026-group-7/commit/27d161d) — 已推送並核對（2026-12-01） |
| 林丞翊 | 依教授要求做延伸分析，建立兩份資料表：隊友對決表（`build_teammate_table.ipynb` → `f1_teammate_h2h.csv`）與 2020–2024 逐站積分表（`build_season_table.ipynb` → `f1_season_points.csv`） | [`bb81bfa`](https://github.com/sean0517/DSSI2026-group-7/commit/bb81bfa) — 已推送並核對（2026-12-02） |
| 林丞翊 | 車手能力分析（`f1_driver_ability.ipynb`）：隊友對決 Bradley–Terry 排名、雨天 vs 晴天檢定、車手 × 賽道檢定，含置換檢定與 BH 校正 | [`bb81bfa`](https://github.com/sean0517/DSSI2026-group-7/commit/bb81bfa) — 已推送並核對（2026-12-02） |
| 林丞翊 | 正賽型車手分析（`f1_sunday_drivers.ipynb`）：以名次預測 Lasso 的樣本外殘差找出常超出預期的車手，含天花板效應調整、隊友相減穩健性、置換檢定與排位 vs 正賽比較 | [`bb81bfa`](https://github.com/sean0517/DSSI2026-group-7/commit/bb81bfa) — 已推送並核對（2026-12-02） |
| 林丞翊 | 冠軍模擬（`f1_title_simulation.ipynb`）：Plackett–Luce 估計實力並模擬 2021–2024 每站結束後的奪冠機率，與只看積分的基準比較 log score 與校準 | [`bb81bfa`](https://github.com/sean0517/DSSI2026-group-7/commit/bb81bfa) — 已推送並核對（2026-12-02） |
| 林丞翊 | 將上述延伸分析的圖與結論整理成 Claude Docs 文件與網頁版 artifact（外部成果）；連結與內容紀錄見 [report/F1 延伸分析成果.md](<report/F1 延伸分析成果.md>)、[report/F1 延伸分析成果整理（2026-12-02）.md](<report/F1 延伸分析成果整理（2026-12-02）.md>) | [`4a38187`](https://github.com/sean0517/DSSI2026-group-7/commit/4a38187) — 已推送並核對（2026-12-15）（外部成果本身不在 repo，commit 的是索引檔） |
| 林丞翊 | 更新 `PROJECT.md`：登記隊友對決表與逐站積分表，新增延伸分析的貢獻紀錄 | [`bb81bfa`](https://github.com/sean0517/DSSI2026-group-7/commit/bb81bfa) — 已推送並核對（2026-12-02） |
| 蔡昇諺 | 依名次預測新方向，以 AI 協作撰寫 [refined proposal](report/proposal_refined.md)：整理研究問題、35 欄賽前特徵、七模型與兩基準的逐年回測設計，補充分群改善有限與研究轉向的理由，並標明模型待修正及重跑項目 | [`abfa411`](https://github.com/sean0517/DSSI2026-group-7/commit/abfa411) — 已推送並核對（2026-12-03） |
| 黃敬翔 | 以 AI 協作依 refined proposal 修正名次預測：`f1_rank_prediction.ipynb` 與 `f1_sunday_drivers.ipynb` 排除賽後天氣（37 → 35 欄）、同分改依起跑位置與 `driverId` 並重新執行；新增同分診斷、各測試年 Lasso 保留變數、依完賽狀態與名次區段的誤差分析；更新 `proposal_refined.md` 第 4、5 節的修訂後結果 | [`b1380ef`](https://github.com/sean0517/DSSI2026-group-7/commit/b1380ef) — 已推送並核對（2026-12-06） |
| 林丞翊 | 以 AI 協作在 `f1_rank_prediction.ipynb` 新增依賽前車隊強弱分組的誤差分析：依車隊前 5 場平均積分在每場的排名分為強隊、中段隊、弱隊，比較 Lasso 與兩個基準線的 MAE、退賽率與平均誤差（表 12、圖 5），各組以場重抽 2,000 次檢定 Lasso 相對照起跑格排的進步（表 13），並列出逐年結果（表 14）；更新 Background 修訂紀錄、Main Findings 與執行狀態說明 | [`03f898a`](https://github.com/sean0517/DSSI2026-group-7/commit/03f898a) — 已推送並核對（2026-12-15） |
| 林丞翊 | 以 AI 協作更新 `PROJECT.md` Data Artifacts：登記上游中間表 `f1_master.csv`、`f1_final.csv`（筆數、主鍵、SHA-256 與下游 notebook 鎖定值核對，並記錄無法在 repo 重現等限制）；修正 `build_teammate_table.ipynb` 過時的登記說明 | [`4a38187`](https://github.com/sean0517/DSSI2026-group-7/commit/4a38187) — 已推送並核對（2026-12-15） |
| 蔡昇諺 | 以 AI 協作將林丞翊的車隊分組分析整理成 [refined proposal](report/proposal_refined.md) 第 4 節的研究發現，新增起跑格基準與 Lasso 的誤差對照表，說明強隊與弱隊的預測誤差雖接近，強隊平均少錯近半名，弱隊的改善仍不明確，並交代組內檢定的限制 | [`982e6d1`](https://github.com/sean0517/DSSI2026-group-7/commit/982e6d1) — 已推送並核對（2026-12-15） |
| 黃敬翔 | 以 AI 協作新增延伸分析 [`f1_rank_median_lasso.ipynb`](finding/f1_rank_median_lasso.ipynb)：以中位數 Lasso（L1 分位數回歸）預測每位車手最可能名次（測試 MAE 3.007 vs 主模型 3.208），與主模型及唯一名次下的匈牙利演算法指派比較，並做樂觀／悲觀情境與預測區間校準 | [`e1a4cd5`](https://github.com/sean0517/DSSI2026-group-7/commit/e1a4cd5) — 已推送並核對（2026-12-15） |
| 黃敬翔 | 以 AI 協作更新 A1 海報草稿（Claude 設計畫布，外部成果）：加入林丞翊的車隊強弱分析與中位數 Lasso 延伸分析、假說改寫為 H₀／H₁ 並說明兩條基準線、組員角色、重新編號與版面調整、45 度賽車插圖；索引與 2026-12-15 版快照見 [report/F1 名次預測海報草稿.md](<report/F1 名次預測海報草稿.md>) | [`f93c1f9`](https://github.com/sean0517/DSSI2026-group-7/commit/f93c1f9) — 已推送並核對（2026-12-26）（外部成果本身不在 repo，commit 的是索引檔與快照） |
| 黃敬翔 | 以 AI 協作在 A1 海報草稿標題列右上角加入流程動畫的 QR code（外部成果），賽車插圖縮小讓出位置；重新輸出 2026-12-26 版海報快照並更新索引 [report/F1 名次預測海報草稿.md](<report/F1 名次預測海報草稿.md>) | [`c834670`](https://github.com/sean0517/DSSI2026-group-7/commit/c834670) — 已推送並核對（2026-12-26）（外部成果本身不在 repo，commit 的是索引檔與快照） |
