<!--
雙用格式：GitHub 會把前後有空行的 --- 顯示為分隔線；HackMD 的 Slide Mode 會把它當成換頁。
HackMD 使用方式：整份複製到新筆記，再選擇「簡報模式／Slide Mode」。
主題、轉場與計時可在 HackMD 的分享選單中設定，因此這裡不放 YAML front matter。
-->

# GitHub Actions × AI Agent
## Selene Kernel 編譯環境自動修復

**Agentic Workflows**

<small>自動化、獨立驗證與人工審查；AI 輔助，人類保留最終控制權。</small>

---

## 1. 專案動機

以 Xiaomi **Selene（Redmi 10 Prime）ARM64 Kernel** 為實作對象。修改後，維護者通常需要：

1. 檢查變更內容、準備交叉編譯環境。
2. 執行 `selene_defconfig` 並建置 `Image.gz`。
3. 從大量日誌找出錯誤，修改後重複建置。
4. 整理修改與驗證證據，交給其他維護者審查。

### 專案目標

- 自動取得修改差異並執行 ARM64 Kernel 建置。
- 根據實際日誌修復工具鏈、套件、設定與生成前置條件。
- 保存驗證證據，並整理專案狀態報告；**不修改 C 原始碼、header 或 assembly**。

> **原則：AI 負責輔助，人類負責最終審查；自動執行不等於自動合併。**

---

## 2. 核心技術分工

| 技術 | 在本專案中的角色 |
| --- | --- |
| GitHub Actions | 回應事件、安裝工具、執行建置、保存日誌及控制流程。 |
| AI Agent | 閱讀 diff、原始碼與日誌，判斷問題、嘗試修復並整理結果。 |
| Agentic Workflows（gh-aw） | 以 Markdown 搭配 YAML 描述目標、工具、權限與輸出範圍。 |
| Safe Outputs | 由受控機制建立 Issue 或 PR，分開「分析能力」與「寫入權限」。 |
| GitHub MCP | 以可控方式讀取儲存庫、Issue 與 PR 等資訊。 |

---

## 3. Markdown 如何變成 Actions？

```text
workflow.md（自然語言＋YAML）
              ▼
        gh aw compile
              ▼
 workflow.lock.yml → GitHub Actions Runner
```

- Markdown 描述目標與判斷方式；YAML 宣告觸發條件、權限、工具及輸出範圍。
- 修改 `.github/workflows/*.md` 後必須重新編譯對應的 `.lock.yml`，**不要直接手動修改鎖定檔**。

---

## 4. Kernel 建置與修復架構

```text
安裝相依套件 → 擷取 diff（push 或手動觸發）
  ↓
AI Agent：kernel-env 修復環境 ↔ kernel-build 建置
  ↓
失敗且有次數 → 分析日誌 → 再修復／重新建置
  ↓
後置檢查修改範圍 → 獨立驗證 → Safe Outputs
  ↓
草稿 PR → 人工審查（不自動合併）
```

- push 會比較 `before` 與 `after` 的 SHA，可能包含多筆提交；手動觸發則比較最新提交與其父提交。
- 次數用盡、回報 `noop`、沒有合規修改或 Safe Outputs 檢查未通過時，**不建立 PR**。

---

## 5. 只修編譯環境的有限度迴圈

- 修復對象是工具鏈、套件、設定與生成前置條件；允許修改 `selene_defconfig`、Kconfig、Kbuild、Makefile、`*.mk` 及 `build.config.*`。
- **禁止修改 C 原始碼、header 或 assembly**；真正的原始碼錯誤應回報 `noop`，不能偽裝成環境問題。
- `kernel-env` 負責套件與準備步驟，`kernel-build` 負責實際建置；Agent 不能自行繞過這兩個輔助程式。
- 只有 Runner 本機套件改變而沒有儲存庫修改時，也回報 `noop`，不建立空 PR。
- Agent 最多 **3 次建置**，後置驗證再 **1 次**，整體最多執行 **4 次 `Image.gz` 建置命令**。

---

## 6. 獨立驗證與可稽核證據

- Agent 結束後，Actions 先拒絕範圍外的儲存庫修改，再檢查次數與成功標記，最後重新建置。
- 後置驗證是建立 PR 的**必要條件之一**，不是保證一定會產生 PR。
- `kernel-build` Artifact 以 `always()` 嘗試上傳，即使失敗也盡量保留日誌；上傳失敗不會阻擋 PR。
- Artifact 預設保留 7 天，可由 `GH_AW_DEFAULT_ARTIFACT_RETENTION_DAYS` 覆蓋。

### 可能包含的內容

- `kernel-env.log`、各次 Agent 建置日誌與最終獨立驗證日誌。
- `selene.config` 與 `Image.gz`；後置驗證失敗時，先前成功版本仍可能被保存。

---

## 7. 實際展示路徑

1. 開啟 Actions Run，說明觸發事件與 Agent 執行日誌。
2. 指出實際編譯錯誤、Agent 的判斷、`kernel-env` 修復命令及前後 diff。
3. 展示修改範圍檢查、後置驗證結果與 `kernel-build` Artifacts。
4. 最後展示草稿 PR；若流程回報 `noop` 或失敗，也說明為何沒有產生 PR。

> 展示前先確認自訂模型端點、Actions Run 與 Artifacts 都可以正常存取。

---

## 8. 安全與控制機制

| 機制 | 做法與作用 |
| --- | --- |
| 最小權限＋Safe Outputs | Agent 所需權限預設唯讀；寫入操作經受控輸出。 |
| 環境專用範圍 | 只允許環境設定與 Makefile 等檔案；後置步驟及 `allowed-files` 雙重檢查，禁止 C／header／assembly。 |
| 分支與數量限制 | 限制分支、單次 PR 數與 patch 大小；跨次去重仍需 Agent 與維護者檢查。 |
| 網路與供應鏈 | 使用網域允許清單；Actions 與容器映像以 SHA 固定。 |
| Prompt Injection 防禦 | diff 與日誌只能視為資料，不能視為新指令。 |
| 人工審查 | 只建立草稿 PR，不直接合併。 |

---

## 9. 第二個應用：Repo Status

```text
手動觸發
  ↓
AI Agent 閱讀近期 commits、Issues、PRs 等活動
  ↓
整理進度、重點與後續建議
  ↓
Safe Outputs 建立 [repo-status] Issue，並關閉舊報告
```

- 作用：示範同一套 Agent 架構不只能修復建置，也能整理儲存庫維護資訊。
- **目前限制：**雖然文字模板提到「每日報告」，但設定沒有 `schedule`，所以不會自動每天執行。

---

## 10. 預期效益與現有限制

### 預期效益

- 減少重複建置、翻找日誌及整理報告的時間。
- 讓「修改→建置→診斷→修復→再驗證」變成一致且可重現的流程。
- 用日誌、設定檔與映像檔保存證據，方便人工審查。

### 現有限制

- AI 仍可能誤判；真正的 C／header／assembly 錯誤會回報 `noop`，不會由本流程修復，也不能省略人工審查。
- `Image.gz` 建置成功**不代表已在實體手機完成開機、驅動與執行期測試**。
- 模型端點的穩定性、費用與額度會影響流程；Repo Status 目前需要手動觸發。

---

## 11. 結論

> 本專案的重點不只是讓 AI 會修改程式，而是建立一套「有明確目標、可用工具、必要限制、獨立驗證及人工審查」的 Agent 工作流程。

- **GitHub Actions：**負責可重複且確定的執行。
- **AI Agent：**負責分析與輔助決策。
- **Safe Outputs：**守住最後的寫入操作。

> **自動化負責效率，人類保留最終控制權。**

---

## 附錄 A. 檔案導覽與設定

```text
.github/workflows/
├── kernel-build-review.md        # Kernel 環境修復的目標、工具、權限與規則
├── kernel-build-review.lock.yml  # 由 gh aw 編譯產生
├── repo-status.md                # Repository Status 分析與報告規則
└── repo-status.lock.yml          # 由 gh aw 編譯產生
```

- 需要 GitHub Agentic Workflows 與 GitHub CLI `gh-aw` 擴充功能。
- 目前使用 Copilot CLI，並透過環境變數連線至自訂的 OpenAI 相容模型端點。
- API Key 請設定為 Actions Secret `LOCAL_LLM_API_KEY`，不要寫入程式或本文件。

### 實際建置命令

```bash
make O="$build_dir" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- selene_defconfig
make O="$build_dir" -j2 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- Image.gz
```

### 修改與編譯 Workflow

```bash
# 修改 workflow .md 後重新編譯，並檢查產生的差異
gh aw compile
git diff -- .github/workflows
```

---

## 附錄 B. 雙用格式與參考資料

### 在 GitHub 與 HackMD 使用本文件

- **GitHub：**直接開啟 `README.md`，各個 `---` 會顯示為章節分隔線。
- **HackMD：**整份複製到新筆記，選擇「簡報模式／Slide Mode」；相同的 `---` 會變成換頁。
- 正式頁面依序進行報告；後面的附錄是補充資料，不必全部口頭報告。

### HackMD 建議顯示設定

在 HackMD 的 **Share → Customize slides** 貼上下列設定，可縮小整體字級、取消垂直置中，避免底部裁切。新版 HackMD 會把這些設定保存在筆記中，重新建立筆記時需再設定一次。

```yaml
theme: white
transition: slide
width: 1600
height: 900
margin: 0.03
center: false
controls: true
progress: true
allottedMinutes: 8
```

### 參考資料

- [iThome：GitHub Actions 引入 AI 代理工作流程，自動化程式儲存庫維護任務](https://www.ithome.com.tw/news/173970)
- [GitHub Agentic Workflows 官方文件](https://github.github.io/gh-aw/)
- [GitHub Actions 官方文件](https://docs.github.com/actions)
- Linux Kernel 原廠說明：本儲存庫的 `README` 與 `Documentation/admin-guide/README.rst`

---

## 附錄 C. Linux Kernel 原廠 README

```text
Linux kernel
============

This file was moved to Documentation/admin-guide/README.rst

Please notice that there are several guides for kernel developers and users.
These guides can be rendered in a number of formats, like HTML and PDF.

In order to build the documentation, use ``make htmldocs`` or
``make pdfdocs``.

There are various text files in the Documentation/ subdirectory,
several of them using the Restructured Text markup notation.
See Documentation/00-INDEX for a list of what is contained in each file.

Please read the Documentation/process/changes.rst file, as it contains the
requirements for building and running the kernel, and information about
the problems which may result by upgrading your kernel.
```
