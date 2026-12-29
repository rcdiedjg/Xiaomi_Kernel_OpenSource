<!--
雙用格式：GitHub 會把前後有空行的 --- 顯示為分隔線；HackMD 的 Slide Mode 會把它當成換頁。
HackMD 使用方式：整份複製到新筆記，再選擇「簡報模式／Slide Mode」。
主題、轉場與計時可在 HackMD 的分享選單中設定，因此這裡不放 YAML front matter。
-->

# GitHub Actions × AI Agent
## Selene Kernel 建置與 Defconfig 提案

<small>AI 審查變更、固定步驟編譯，成功後才可能建立草稿 PR。</small>

---

## 1. 專案動機

以 Xiaomi **Selene（Redmi 10 Prime）ARM64 Kernel** 為實作對象。Kernel 變更後，維護者通常需要：

1. 檢查此次 push 或手動觸發的 diff。
2. 判斷是否需要微調 `arch/arm64/configs/selene_defconfig`。
3. 執行 `selene_defconfig` 並建置 `Image.gz`。
4. 查看日誌與產物，再人工審查草稿 PR。

### 專案目標

- 自動擷取觸發範圍的變更，交給 AI Agent 審查。
- 必要時只對 `selene_defconfig` 進行最小、有證據支援的調整。
- 由固定步驟建置，並保存日誌、設定檔與映像檔。

> **原則：AI 可提出有限度的設定變更；PR 需通過建置門檻，最終仍由人類審查。**

---

## 2. 核心技術分工

| 技術 | 在本專案中的角色 |
| --- | --- |
| GitHub Actions | 安裝工具、擷取 diff、執行固定建置、上傳產物。 |
| AI Agent | 審查觸發變更；必要時微調 `selene_defconfig`，或回報 `noop`。 |
| Agentic Workflows（gh-aw） | 以 Markdown 搭配 YAML 描述目標、工具、權限與輸出範圍。 |
| Safe Outputs | 依規則建立 Kernel 草稿 PR，以及 Repo Status Issue。 |
| GitHub MCP | 讀取儲存庫、Issue 與 PR，並協助檢查重複提案。 |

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

## 4. Kernel 實際執行架構

```text
push（selene-r-oss 且路徑符合）或手動觸發
  ↓
安裝建置套件 → 擷取此次觸發的 diff
  ↓
AI Agent 審查 → 必要時微調 selene_defconfig
  ↓
Agent 成功 → 固定步驟執行 defconfig／Image.gz
  ↓
上傳 kernel-build Artifact
  ↓
整個 Agent Job 成功 → Safe Outputs 可建立草稿 PR
```

- push 比較 `before` 與 `after`；手動觸發則比較最新提交與其父提交。
- 沒有充分調整理由時回報 `noop`；重複提案不重複建立 PR。
- 建置失敗會阻擋 PR；草稿 PR 不會自動合併。

---

## 5. AI 實際做的事

1. 讀取 `trigger.diff`、Kconfig、Makefile 與現有 defconfig。
2. 判斷是否需要調整；每個 `CONFIG` 符號都須有 Kconfig 依據。
3. Prompt 要求只最小修改 `arch/arm64/configs/selene_defconfig`。
4. 無充分理由時回報 `noop`；有調整時最多提出一個草稿 PR。

> Prompt 禁止修改 C／header／assembly、Workflow 或其他設定；AI 不執行 `make`，也不安裝套件。

---

## 6. 固定建置與發布門檻

```bash
make O="$build_dir" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- selene_defconfig
make O="$build_dir" -j2 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- Image.gz
```

- Agent 執行成功後，後置步驟才執行上述命令；建置結果放在獨立目錄。
- `kernel-build` Artifact 以 `always()` 嘗試上傳，保存 `kernel-build.log`；成功時另有 `selene.config` 與 `Image.gz`。
- Artifact 設定保留 7 天；整個 Agent Job（含建置）成功，Safe Outputs 才可能建立草稿 PR。
- 建置失敗就不建立 PR；AI 不得宣稱自己已執行或通過建置。

---

## 7. 實際展示路徑

1. 開啟 Actions Run，說明觸發事件與擷取的 diff。
2. 展示 AI 對 defconfig 的判斷、修改內容或 `noop` 原因。
3. 查看後置 `selene_defconfig`／`Image.gz` 日誌與 Artifact。
4. 若整個 Job 成功且有提案，展示草稿 PR；失敗則說明 PR 被阻擋。

> 展示前先確認模型端點、Actions Run、Artifacts 與 PR 都可以正常存取。

---

## 8. 安全與控制機制

| 機制 | 做法與作用 |
| --- | --- |
| 最小權限 | `contents` 與 `pull-requests` 為讀取；寫入操作經 Safe Outputs 受控。 |
| 修改與輸出範圍 | Prompt 限制只改 defconfig；PR 輸出另以 `allowed-files` 過濾。 |
| PR 限制 | 草稿、最多 1 個，並限制分支、base、patch 文件數與大小。 |
| 建置門檻 | 後置固定建置失敗時，Safe Outputs 不建立 PR。 |
| Prompt Injection 防禦 | diff、原始碼與日誌只能視為資料，不能視為新指令。 |
| 人工審查 | 草稿 PR 不自動合併，仍由維護者決定是否接受。 |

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

- 作用：示範 AI Agent 也能整理儲存庫維護資訊；這個報告流程與 Kernel 建置分開觸發與執行。
- **目前限制：**雖然文字模板提到「每日報告」，但設定沒有 `schedule`，所以不會自動每天執行。

---

## 10. 預期效益與現有限制

### 預期效益

- 自動整理觸發 diff，減少重複檢查與輸入建置命令的時間。
- 對 defconfig 提出有 Kconfig 依據的最小建議，並檢查重複 PR。
- 保存日誌、設定檔與映像檔，讓建置結果可以追溯。

### 現有限制

- AI 仍可能誤判或提出不適當設定，不能省略人工審查。
- 流程規定不修改 C／header／assembly，這類錯誤仍需維護者處理。
- `Image.gz` 建置成功**不代表已在實體手機完成開機、驅動與執行期測試**；Repo Status 目前也需要手動觸發。

---

## 11. 結論

> 實際流程是「AI 審查與有限度 defconfig 提案＋固定建置＋受控草稿 PR」，Repo Status 則負責整理儲存庫狀態。

- **GitHub Actions：**安裝工具、擷取 diff、執行建置與上傳產物。
- **AI Agent：**必要時只微調 `selene_defconfig`，或回報 `noop`；Repo Status 則整理報告。
- **Safe Outputs：**Kernel 草稿 PR 受建置結果與範圍規則約束；Repo Status 輸出報告 Issue。

> **自動化負責重複工作，人類保留最終審查與合併權。**

---

## 附錄 A. 檔案導覽與設定

```text
.github/workflows/
├── kernel-build-review.md        # Kernel AI 審查、defconfig 提案與建置規則
├── kernel-build-review.lock.yml  # 由 gh aw 編譯產生
├── repo-status.md                # Repository Status 分析與報告規則
└── repo-status.lock.yml          # 由 gh aw 編譯產生
```

- 需要 GitHub Agentic Workflows 與 GitHub CLI `gh-aw` 擴充功能。
- Kernel 的 AI 審查與 Repo Status 使用 Copilot CLI 及自訂的 OpenAI 相容模型端點；Kernel 編譯由 Actions 固定步驟執行。
- 兩個流程的 API Key 請設定為 Actions Secret `LOCAL_LLM_API_KEY`，不要寫入程式或本文件。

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

---

https://hackmd.io/@rcdiedjg/SyF-0VlG7g
