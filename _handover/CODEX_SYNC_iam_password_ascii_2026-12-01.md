# IAM 密碼字元限制交接（2026-12-01）

## 基準與交付

- Repo：`Pcc329/solution-finder`。
- 基準：`main` / `a4241a4`，PR #319 squash merge 後。
- 分支：`fix/iam-password-ascii-2026-12-01`；實作 commit：`f146d6176b02e794e1bd44d0190142db60456de4`，後續僅補記本文件的 PR 資訊。
- PR：[PR #324](https://github.com/Pcc329/solution-finder/pull/324)，base `main`；保持 open、未合併。
- 依據：`codex_spec_iam_password_ascii_2026-12-01.md`。

## 修改內容與檔案

| 檔案 | 修改 |
| --- | --- |
| `_lib/password-policy.js` | 僅在最少 8 個字元檢查後、72 bytes 檢查前，加入規格指定的 `^[\x21-\x7E]+$` 檢查與錯誤訊息 |
| `public/auth-gate.js` | 僅替換主動改密碼、首次登入改密碼、申請帳號三處提示，改為「僅限英文、數字與符號」 |
| `tests/iam-p2.test.mjs` | 更新中文密碼預期與 76 字元 ASCII 超長案例；新增字元、長度邊界、相容性與回應／log 隱私測試 |
| `tests/iam-p2-signup.test.mjs` | 更新超長案例、提示文字及中文密碼零 fetch 測試；兩個成功申請案例的密碼改為 72 字元 ASCII，保留 Unicode 姓名與 email 正規化的原斷言 |
| `tests/iam-p2-gate.test.mjs` | 僅更新提示文字的斷言字串 |
| `tests/iam-p2-account-menu.test.mjs` | 僅更新提示文字的斷言字串 |
| `_handover/CODEX_SYNC_iam_password_ascii_2026-12-01.md` | 本交接文件 |
| `_handover/evidence/iam-password-ascii-2026-12-01/` | 完整測試 log、npm test log、測試清單與範圍驗證 JSON |

密碼不做 trim、正規化或大小寫轉換。原有 72 bytes、不得與目前密碼相同、不得包含帳號、常見密碼等規則及順序均保留。前端仍以 textContent 顯示伺服器錯誤，沒有新增前端字元檢查。

完整交付的 `git diff --cached --stat`：

```text
 .../CODEX_SYNC_iam_password_ascii_2026-12-01.md    |   87 +
 .../full-suite.tap.log                             | 4751 ++++++++++++++++++++
 .../iam-password-ascii-2026-12-01/npm-test.log     |  126 +
 .../verification.json                              |  120 +
 _lib/password-policy.js                            |    1 +
 public/auth-gate.js                                |    4 +-
 tests/iam-p2-account-menu.test.mjs                 |    4 +-
 tests/iam-p2-gate.test.mjs                         |    2 +-
 tests/iam-p2-signup.test.mjs                       |   15 +-
 tests/iam-p2.test.mjs                              |   74 +-
 10 files changed, 5171 insertions(+), 13 deletions(-)
```

## 測試結果

| 執行 | 總數 | 通過 | 失敗 | Exit |
| --- | ---: | ---: | ---: | ---: |
| 全套：28 個明確列出的 `.test.mjs`／`.test.cjs`，`node --test --test-reporter=tap <檔案清單>` | 782 | 782 | 0 | 0 |
| `tests/sf-mcp/` 內的 `npm test` | 98 | 98 | 0 | 0 |

兩次執行均無 cancelled、skipped 或 todo。MCP 的 98 項包含於全套 782 項，兩者不可相加。Node 版本與完整檔案清單見 `verification.json`。

基準 repo 根目錄沒有 package.json，因此無法在根目錄執行 npm test；沿用既有 IAM 交接所記載的明確 Node 測試清單執行全套，並另外執行既有 MCP package 的 npm test，沒有新增或修改套件設定。MCP 測試依賴使用工作區既有、與 lockfile 相同版本的套件。既有保護測試引用的 `d9f1529` 不在 squash 後 main 的歷史內，已從本機既有 repo fetch 該真實 commit，原守門測試不變。

新增測試使用 synthetic 密碼、mock globalThis.fetch；未呼叫正式 Supabase 或修改任何使用者帳號。涵蓋中文、全形英數、空白、tab、emoji、混入中文、首尾空白、換行、CR、NUL、DEL、NBSP、組合字元，以及所有 32 個可列印 ASCII 符號、恰好 72 與超過 72 字元。7 個 emoji 仍先回最少 8 字元錯誤。

### 舊密碼相容性（規格 4.2 第 5、6 項）

- `change-password accepts a Chinese current password and an ASCII new password; must-change=false (P4)`：200；目前中文密碼原樣送至 mock password grant，僅合法 ASCII 新密碼用於更新。
- `change-password accepts a Chinese current password and an ASCII new password; must-change=true (P4)`：同樣驗證首次登入強制改密碼流程可使用中文舊密碼，成功清除旗標。
- `login accepts an existing Chinese password exactly like an ASCII password (P3)`：兩種密碼均 200，回應及 session cookie 一致；中文密碼原樣送至 mock password grant。
- `legacy Chinese password grant errors expose no passwords in responses or logs`：登入與變更密碼的 grant 失敗均 401，回應不含 synthetic 新舊密碼，log 為空。
- `signup rejects a Chinese password before any fetch and exposes no password in responses or logs`：400 與精確新訊息，`ctx.calls.length === 0`。
- `password policy rejects non-ASCII characters`：8 個 emoji 與 8 個中文作為新密碼均 400，新訊息正確，`grantCalls().length === 0`。

## 範圍驗證

- `git diff --check` 通過；變更僅限上述六個程式／測試檔及 `_handover/`。
- 自動比對確認 password-policy.js 只增加規格指定一行；auth-gate.js 只替換三處提示；gate 與 account-menu 測試只修改提示斷言。
- 對基準 a4241a4 比對共 43 個受保護檔案，內容逐一一致，LF SHA-256 存於 verification.json。
- `api/auth.js`、`api/solutions.js`、`api/claude.js`、`api/ask.js`、`api/stats.js`、`vercel.json`、全部 `migrations/` 與 `supabase/functions/` 無變更。
- 共用密碼畫面文字保持原樣。

## 已知影響

已設定中文密碼的使用者仍可登入；若要改密碼，新密碼必須是 U+0021～U+007E 的可列印 ASCII，且不含空白。沒有強制使用者變更舊密碼。

MCP 授權頁不受本 PR 影響，因為該頁不使用 passwordPolicyError。

## 測試證據

目錄：`_handover/evidence/iam-password-ascii-2026-12-01/`。Log 僅將 CRLF 正規化為 LF，內容完整保留。

| 檔案 | SHA-256（LF） |
| --- | --- |
| `full-suite.tap.log` | `48a5245ac8d151a507e5f6a8a9065b46ebffbc639d78371d2c5796b76c274cec` |
| `npm-test.log` | `1d362ac067f82bed0460a0b3b9793ac7f65e443180a4fbba9be7ab9536fa29cf` |

`verification.json` 包含測試命令、完整清單、計數、程式差異統計、精確修改範圍驗證及受保護檔案雜湊。
