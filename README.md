# factory-lab

AI 工程工廠 v0.0：只有規則，沒有產品功能。規劃文件在上一層的 `docs/v2/`。

| 指令 | 做什麼 | 時間 |
|---|---|---|
| `npm run check` | 總檢查，14 道 | 約 16 秒 |
| `npm run drill` | 演練：故意放入 29 種違規，確認每一道都會擋 | 約 1 分鐘 |
| `npm run rules:prove` | 規則突變：逐條關掉規則，看有沒有案例會發現 | 約 1 分鐘 |
| `npm run spec` | 檢查規格並產生 `specs/preview.md` | 1 秒 |

第一次使用：`npm install`，然後 `git config core.hooksPath factory/hooks`（提交前自動檢查）。

## 怎麼送進主線

main 不能直接推，一定要經過 PR。agent 用 bot 身分 `factory-bot-tonychicken[bot]`，不用負責人的帳號。

1. 開分支，提交（提交前自動跑 `npm run check`）。
2. bot 推送、開 PR、開啟自動合併。
3. GitHub 上的 CI 重跑 `npm run check`（必要的狀態檢查 `check`）。
4. 改到 `.github/CODEOWNERS` 列出的路徑：等負責人核准。沒改到：CI 過了就自動合併。
5. 分支要先更新到最新的 main 才能合併。

設定的理由見上一層的 `第一階段-工廠怎麼串起來.md`。
