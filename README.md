<!--
雙用格式：GitHub 會把前後有空行的 --- 顯示為分隔線；HackMD 的 Slide Mode 會把它當成換頁。
HackMD 使用方式：整份複製到新筆記，再選擇「簡報模式／Slide Mode」。
主題、轉場與計時可在 HackMD 的分享選單中設定，因此這裡不放 YAML front matter。
-->

# GitHub Actions
## Selene Kernel 自動編譯

---

## 1. 專案動機

以 Xiaomi **Selene（Redmi 10 Prime）ARM64 Kernel** 為實作對象。修改後，維護者通常需要：

1. 檢查變更內容、準備交叉編譯環境。
2. 執行 `selene_defconfig` 並建置 `Image.gz`。
3. 查看建置日誌，下載設定檔與映像檔。

### 專案目標

- 透過 push 或手動觸發，自動執行 ARM64 Kernel 編譯。
- 統一工具鏈與建置命令，減少手動操作。
- 保存日誌、設定檔與 `Image.gz`，方便後續檢查。

> **原則：這個流程只負責編譯與保存結果；後續判斷保留給人類。**

---

## 2. 核心技術分工

| 技術 | 在本專案中的角色 |
| --- | --- |
| GitHub Actions | 安裝工具、執行 Kernel 編譯、保存日誌與產物。 |
| AI Agent | 用於 Repo Status，讀取儲存庫活動並整理報告，不負責修改 Kernel。 |
| Agentic Workflows（gh-aw） | 以 Markdown 搭配 YAML 描述目標、工具、權限與輸出範圍。 |
| Safe Outputs | 用於建立 Repo Status Issue，分開「分析能力」與「寫入權限」。 |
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

## 4. Kernel 純編譯架構

```text
push（限定分支與路徑）或手動觸發
  ↓
安裝 ARM64 交叉編譯工具
  ↓
執行 selene_defconfig
  ↓
建置 Image.gz
  ↓
上傳 kernel-build Artifact
```

- 流程只執行固定的編譯步驟，**不更動儲存庫內容**。
- 建置失敗時保留錯誤日誌，等待人類處理。

---

## 5. 實際編譯命令

```bash
make O="$build_dir" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- selene_defconfig
make O="$build_dir" -j2 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- Image.gz
```

- `O="$build_dir"`：將建置結果放在獨立目錄，不污染原始碼。
- `ARCH=arm64` 與 `CROSS_COMPILE=aarch64-linux-gnu-`：指定 ARM64 交叉編譯。
- `-j2`：使用 2 個平行工作，降低 Runner 記憶體壓力。
- 每次觸發只執行一次固定建置，直接產生結果與日誌。

---

## 6. 建置結果與可稽核證據

- Actions 執行 `selene_defconfig` 與 `Image.gz` 建置，並保存完整輸出。
- `kernel-build` Artifact 以 `always()` 嘗試上傳，即使失敗也盡量保留日誌。
- Artifact 預設保留 7 天，可由 `GH_AW_DEFAULT_ARTIFACT_RETENTION_DAYS` 覆蓋。
- 建置失敗時只回報錯誤與日誌，等待人類處理。

### 可能包含的內容

- `kernel-build.log`：完整的建置日誌。
- `selene.config`：建置成功時使用的 Kernel 設定。
- `Image.gz`：建置成功時產生的 ARM64 Kernel 映像檔。

---

## 7. 實際展示路徑

1. 開啟 Actions Run，說明 push 或手動觸發方式。
2. 依序展示 `selene_defconfig` 與 `Image.gz` 的建置日誌。
3. 說明成功或失敗結果；失敗時直接指出日誌中的錯誤。
4. 下載 `kernel-build` Artifact，展示日誌、`selene.config` 與 `Image.gz`。

> 展示前先確認 Actions Run 與 Artifacts 都可以正常存取。

---

## 8. 安全與控制機制

| 機制 | 做法與作用 |
| --- | --- |
| 唯讀編譯 | Kernel 流程只產生建置結果，不更動儲存庫內容。 |
| 最小權限 | 不需要的儲存庫寫入權限不予開放，降低憑證濫用風險。 |
| 網路與供應鏈 | 使用網域允許清單；Actions 與容器映像以 SHA 固定。 |
| Prompt Injection 防禦 | Repo Status 讀取的內容只能視為資料，不能視為新指令。 |
| 人工判斷 | 編譯錯誤的診斷、修改與後續測試仍由維護者負責。 |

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

- 作用：示範 AI Agent 也能整理儲存庫維護資訊；這個報告流程與 Kernel 編譯各自獨立。
- **目前限制：**雖然文字模板提到「每日報告」，但設定沒有 `schedule`，所以不會自動每天執行。

---

## 10. 預期效益與現有限制

### 預期效益

- 減少手動準備工具鏈、輸入命令及整理建置結果的時間。
- 讓每次編譯使用一致的設定與命令，結果更容易重現。
- 用日誌、設定檔與映像檔保存結果，方便後續檢查。

### 現有限制

- 這個流程**只負責編譯與保存結果，不處理編譯錯誤**，失敗後仍需要人類判斷。
- `Image.gz` 建置成功**不代表已在實體手機完成開機、驅動與執行期測試**。
- Kernel 編譯受 Runner 工具鏈與資源限制；Repo Status 則受模型端點影響，且目前需要手動觸發。

---

## 11. 結論

> 本專案將 Kernel 維護拆成兩個獨立流程：GitHub Actions 負責純編譯，AI Agent 負責整理 Repo Status。

- **GitHub Actions：**安裝工具、執行固定命令、上傳日誌與產物。
- **AI Agent：**讀取儲存庫活動並整理報告，不修改 Kernel。
- **Safe Outputs：**只用於 Repo Status 的受控 Issue 輸出。

> **編譯交給自動化，錯誤判斷與後續修改保留給人類。**

---

## 附錄 A. 檔案導覽與設定

```text
.github/workflows/
├── kernel-build-review.md        # Kernel 編譯流程的目標、工具與權限
├── kernel-build-review.lock.yml  # 由 gh aw 編譯產生
├── repo-status.md                # Repository Status 分析與報告規則
└── repo-status.lock.yml          # 由 gh aw 編譯產生
```

- 需要 GitHub Agentic Workflows 與 GitHub CLI `gh-aw` 擴充功能。
- Kernel 編譯由 Actions 工具鏈執行；Repo Status 使用 Copilot CLI 與自訂的 OpenAI 相容模型端點。
- Repo Status 的 API Key 請設定為 Actions Secret `LOCAL_LLM_API_KEY`，不要寫入程式或本文件。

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
