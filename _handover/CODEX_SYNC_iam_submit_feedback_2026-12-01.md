# IAM 送出回饋交接（2026-12-01）

## 基準與狀態

- Repo：`Pcc329/solution-finder`。
- 基準：`main` / `b032f1a3449b297636cad9ce01ded9dce6b1c775`（PR #324 squash merge 後）。
- 分支：`fix/iam-submit-feedback-2026-12-01`；實作 commit：`3762b9bdbe891e43cbcf5cc5d82607332053c1d7`，後續僅補記本文件的 PR 資訊。
- 依據：`codex_spec_iam_submit_feedback_2026-12-01.md`。
- PR：[PR #325](https://github.com/Pcc329/solution-finder/pull/325)，全套 807／807 通過後建立；保持 open、未合併。

## 修改檔案

| 檔案 | 修改 |
| --- | --- |
| `public/auth-gate.js` | 僅修改 form submit 處理與 logoutAccount；加入處理中／成功文字、reloading 旗標及 aria-busy |
| `tests/iam-p2-gate.test.mjs` | 新增個人／共用登入、強制變更密碼的 pending、成功、失敗及密碼不一致測試；DOM mock 補按鈕文字與 attribute 方法、延後回應能力 |
| `tests/iam-p2-account-menu.test.mjs` | 新增浮動／導覽兩處登出及主動變更密碼測試；DOM mock 支援導覽入口、attribute selector 與 removeAttribute；原登出成功新增維持停用斷言，原失敗新增文字還原斷言 |
| `tests/iam-p2-signup.test.mjs` | 新增申請 pending、成功畫面替換、失敗與密碼不一致測試；DOM mock 補初始按鈕文字、attribute 方法與延後回應能力 |
| `tests/unified-nav.test.mjs` | 使用者例外授權：僅補 DOM mock 的 removeAttribute，並將登出成功後 disabled 預期由 false 改為 true |
| `_handover/CODEX_SYNC_iam_submit_feedback_2026-12-01.md` | 本交接文件 |
| `_handover/evidence/iam-submit-feedback-2026-12-01/` | 測試 log、計數與範圍／雜湊驗證 JSON |

完整交付的 `git diff --cached --stat`：

```text
 .../CODEX_SYNC_iam_submit_feedback_2026-12-01.md   |   89 +
 .../full-suite.tap.log                             | 4901 ++++++++++++++++++++
 .../targeted-tests.tap.log                         |  878 ++++
 .../verification.json                              |  147 +
 public/auth-gate.js                                |   28 +-
 tests/iam-p2-account-menu.test.mjs                 |   77 +-
 tests/iam-p2-gate.test.mjs                         |   90 +-
 tests/iam-p2-signup.test.mjs                       |   53 +-
 tests/unified-nav.test.mjs                         |    3 +-
 9 files changed, 6256 insertions(+), 10 deletions(-)
```

## 行為

送出前保存原文字並停用按鈕，以 textContent 設定表格指定的處理中文字，同時設定 aria-busy="true"。成功且 reload 的分支先設 reloading=true 並顯示成功文字，finally 不還原按鈕。伺服器或網路失敗時，還原原文字與可按狀態，移除 aria-busy，保留既有錯誤訊息。

reloading 旗標是必要的，因為 reload() 只發出重新載入指令，不會等待新頁面載完；沒有旗標，finally 會在載入期間重新啟用按鈕。

所有新按鈕回饋文字使用 U+2026「…」與 textContent；密碼不一致仍在停用之前 return。申請成功、主動改密碼成功及登入後需強制改密碼的畫面替換邏輯保持原樣。

## 六種情況與測試對應

| 規格 4.1 情況 | 測試 |
| --- | --- |
| 個人帳號登入 | `personal login feedback stays busy while pending and disabled after reload`；`personal login 400/network restores button text and removes busy state` |
| 共用密碼登入 | `shared login feedback stays busy while pending and disabled after reload` |
| 申請帳號 | `signup feedback stays busy while pending then replaces the form on success`；`signup 400/network restores button text and removes busy state` |
| 首次登入強制改密碼 | `forced password change feedback stays busy while pending and disabled after reload`；`forced password change 400/network restores button text and removes busy state` |
| 主動變更密碼 | `voluntary password change shows pending feedback and replaces the card on success`；`voluntary password change 400/network restores button text and removes busy state` |
| 登出（兩處入口） | `floating/navigation user/shared logout feedback stays busy while pending and disabled after reload`；`floating/navigation logout 500/network restores button text and removes busy state` |

另有 signup、forced、voluntary 三種密碼不一致測試，確認文字、disabled、aria-busy 均未改變且沒有送出 fetch；`login requiring password change replaces the pending form without reloading` 確認 F4 畫面替換。表內斜線代表參數化測試展開後的各名稱，完整名稱見 log。

## 測試結果與例外授權

| 執行 | 總數 | 通過 | 失敗 |
| --- | ---: | ---: | ---: |
| 允許修改的三組 IAM 測試 | 144 | 144 | 0 |
| 初次完整測試，28 檔 | 807 | 803 | 4 |
| 例外授權修改後完整測試，28 檔 | 807 | 807 | 0 |

執行方式為 `node --test --test-reporter=tap <明確檔案清單>`；根目錄沒有 package.json，沿用既有全套執行方式。Node v24.14.1。新增 25 項測試，所有外部請求與 reload 均為 synthetic mock。

4 項失敗均位於未列入規格第三節的 `tests/unified-nav.test.mjs`：

- 第 284 行，user/shared 登出成功仍要求 button.disabled=false，與 F2 相反。
- 第 75 行附近的 Element DOM mock 沒有 removeAttribute，500/network 登出失敗流程因此無法測試移除 aria-busy。

使用者於 2026-12-01 明確給予例外授權，允許在此檔只補一行 `removeAttribute(name) { delete this.attributes[name]; }`，並將上述共用成功斷言由 false 改為 true。原因是既有成功斷言與 F2「reload 後維持停用」直接衝突，且 DOM mock 缺少移除 aria-busy 所需方法。已嚴格依授權只完成這兩處差異；其他斷言未刪除或放寬，500/network 失敗後 enables retry 的兩個測試本體與原基準完全相同。

最後全套測試 exit 0，807 tests／807 pass／0 fail／0 cancelled／0 skipped／0 todo；確認全部通過後才建立 PR。驗證腳本另逐字核對 unified-nav.test.mjs 等於基準套用上述兩處變更的結果，沒有其他修改。

## 範圍與歷史 commit

- 已執行 `git fetch origin main pull/319/head`，依規格取得禁區比對所需 d9f1529 的歷史，不改原有禁區測試。
- `git diff --check` 通過；只修改上述四個原允許的程式／測試檔、使用者例外授權的 unified-nav.test.mjs 與 `_handover/`。
- 自動比對確認 auth-gate.js 的兩個處理函式之外內容與 b032f1a 完全一致。
- 原 IAM gate、account-menu 與 signup 測試的所有既有測試本體與斷言皆保留，只有規格 5.2 允許的新增登出斷言。
- 58 個受保護檔案逐一比對內容一致，LF SHA-256 存於 verification.json；涵蓋 api/ 全部、_lib/ 全部、AGENTS.md、vercel.json、migrations/、supabase/functions/ 及受版控 HTML。
- api/solutions.js、api/claude.js、api/ask.js 禁區三檔無變更；沒有新增套件、inline event handler，沒有變更頁面 script 標籤、API 或登入流程。

證據目錄：`_handover/evidence/iam-submit-feedback-2026-12-01/`；`targeted-tests.tap.log` 保存 144／144 結果，`full-suite.tap.log` 保存最後全套 807／807 結果，`verification.json` 保存初次失敗名稱、例外授權狀態、最終計數、完整測試清單、log SHA-256 與範圍驗證。

完整測試 log 的 LF SHA-256：`7897910fef87acbf5793eda8f31c90ed1e9f454742c9111d8fd701155a47d42a`。Log 只將 CRLF 正規化為 LF，內容完整保留。
