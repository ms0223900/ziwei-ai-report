# 課程 Checkpoint 對照表（cp-01～cp-09）

> 來源：Notion「cp 對照表與缺口清單（2026-10-05 盤點）」。**2026-10-14 因移除「追問」商業邏輯，cp-01～cp-09 整條鏈已重切**，新的 SHA 與 `cp-NN-start`／`cp-NN-done` 分支見下表，重切說明見〈2026-10 重切〉。  
> Rescue 與換 cp 的時機：[`rescue-kit.md`](./rescue-kit.md)。

## 名詞

- **cp（checkpoint）**：課堂上可以切換、可以恢復的程式狀態。
- **起始版**：學員跟做的起點；不一定等於上一個 cp 的完成版，請以下方對照表與分支實際內容為準。
- **完成版**：該單元做完的樣子。
- 新 SHA **不在 `main` 的 first-parent 線上**，請用 `cp-NN-start`／`cp-NN-done` 分支切換（`git switch cp-04-done`）。舊 SHA 仍是 `main` 上的 commit，直接 `git checkout <舊 SHA>` 也看得到（用途見〈2026-10 重切〉）。

## repo 單元編號 ≠ 課程單元

repo 的 `docs/specs/*-unitN-*` 與 `docs/user-stories/ziwei-unitN-*` 用的是 repo 單元編號。只有 4～7 跟課程單元一對一，其餘有位移：

| 課程單元 | repo 單元 |
| --- | --- |
| 1 共用起點 | unit1（MVP）＋ unit2（商業入口） |
| 2 會員／資料／權限 | unit3（membership） |
| 3 收費模式與方案規格 | 無獨立程式，沿用 unit3 |
| 4～7 | unit4～unit7 |
| 8 成功／失敗驗測與處置 | unit8（verification-matrix） |
| 9 商業模式演練與缺口 | 無 repo 單元，只有 [`docs/unit9/`](./unit9/) 文件 |

## 對照表

> **2026-12-03 遠端分支快照（Asia/Taipei，修鏈後）**：起始版／完成版為各 `cp-NN-start`／`cp-NN-done` 分支的實際 tip，並非保證錄製時仍不變；錄前先 `git fetch origin` 重新核對。當日以 `-s ours` merge 補上 cp-02、cp-05～cp-09 的祖先鏈（全程 fast-forward、未改寫歷史，各分支檔案樹與修鏈前完全相同、只有 SHA 不同）；修鏈後 cp-01～cp-09 皆符合 `start ⊂ done`，且除 cp-02→cp-03 外皆符合 `done ⊂ 下一個 start`，cp-09-start 等於 cp-08-done。各修復分支已跑型別檢查與測試皆通過（cp-05-start 267、cp-05-done 340、cp-06-done 441、cp-07-done 644、cp-08/09-done 680 個測試；僅為 repo 內測試，不代表實際 Supabase 或付款驗收已通過）。**仍待確認**：① cp-02-done 含 `/dev-tamper` 示範頁（3 個檔案），cp-03 維持現狀不含，故 cp-02-done 不是 cp-03-start 的祖先（已決定維持）；② cp-04-done 的 `scripts/course-recording-reset.*`（PR #140）只在 cp-04-done，cp-05 起不帶；③ `lib/payments/checkout-env.test.ts` 同一路徑在不同分支是**兩份不同的測試**，並非消失：cp-04-done 的是 PR #140（`689be59`）新增、測 `ECPAY_WEBHOOK_UNREACHABLE` 開關的 `webhook unreachable switch`，對應 #140 改的 `checkout-env.ts`；cp-05-start／done 沒有 #140（cp-05 從 #140 之前的 cp-04-done 分出），`checkout-env.ts` 無此開關，故無此測試；cp-06 起的是單元 6 US-001（`3182da2`）的 `period return url`，測 `ECPAY_PERIOD_RETURN_URL`，與 cp-04-done 那份無關。修鏈用 `-s ours` 接上 cp-04-done 後，歷史上算含 #140，但 cp-05 起的檔案樹不含其內容；若要帶入須手動挑檔，且會與單元 6 同名測試衝突。

| cp | 課程單元 | repo 單元 | 起始版（`cp-NN-start`） | 完成版（`cp-NN-done`） | 舊 SHA（legacy tag）起始 → 完成 | 完成版對應的合併（舊鏈） |
| --- | --- | --- | --- | --- | --- | --- |
| cp-01 | 1 共用起點 | unit1＋unit2 | `df400d3` | `9e8cb86` | `df400d3` → `eca1478` | unit2 #24 之後的 `chore: enable commercial preview on production builds` |
| cp-02 | 2 會員／資料／權限 | unit3 | `9e8cb86` | `5af802f` | `eca1478` → `141bc26` | `feat(grant-access): enhance grant access functionality and tests` |
| cp-03 | 3 收費模式與方案規格 | （無） | `bb957ac` | `bb957ac` | `141bc26` → `141bc26` | 舊鏈沿用 cp-02 完成版，只多講方案卡與付款交棒表 |
| cp-04 | 4 訂單／付款／Webhook | unit4 | `37b196b` | `47b0fd5` | `141bc26` → `11e1622` | #50 unit4 US-023 |
| cp-05 | 5 點數制 | unit5 | `02e5053` | `5dbad73` | `11e1622` → `85f56da` | #65 剩 1 點解鎖修正 |
| cp-06 | 6 訂閱制 | unit6 | `8174e5c` | `ebd88e2` | `85f56da` → `7028644` | #79 訂閱 reset SQL（A/B/C/D 固定 UUID） |
| cp-07 | 7 付款後交付與最小營運 | unit7 | `909bf5b` | `730f017` | `7028644` → `cd7d5b1` | #93 頁首帳號連首頁 |
| cp-08 | 8 成功／失敗驗測與處置 | unit8 | `7ef6279` | `eebf724` | `cd7d5b1` → `5883f8d` | #98 單元 8 驗測 playbook |
| cp-09 | 9 商業模式演練與缺口 | （無） | `eebf724` | `9ca22ae` | `5883f8d` → `a77b641` | #99 cp 對照表、Rescue Kit 與單元 9 素材 |

> **歷史說明（2026-10-30 `service_role` backport）**：當時採 fast-forward 合併各 grant PR；後續分支已有更新，現行 tip 以上表 2026-12-03 快照為準。合併方式見〈2026-10-30 service_role grants〉。`cp-01-start` 仍為 `df400d3`（該 tip 尚無 migrations，未加 grant）。

### 切點判斷

> 切點的判斷理由沿用重切前的舊鏈；括號內是重切鏈 tip，再經 2026-10-30 `service_role` grant 一筆 commit 後的 tip 見上表。cp-01、cp-02、cp-04、cp-05 的完成版多了一個修正 commit（見〈2026-10 重切〉），cp-06～cp-09 的內容與舊鏈完全相同（grant 除外）。

- **cp-01 起始版** `df400d3`（不變）：Next.js scaffold（AGENTS.md 的 Checkpoint A1）。之前的 commit 只有 spec 與 skill；無 migrations，未加 `service_role` grant。
- **cp-01 完成版** `eca1478`（重切 `36bd062` → grant 後 `9e8cb86`）：unit2 最後一個 commit；下一個是 unit3 spec（#25）。
- **cp-02 完成版** `141bc26`（重切 `74a4735` → grant 後 `bb957ac`）：unit3 最後一個 commit（grant 金手指補強）；下一個是 unit4 spec（#39）。
- **cp-04 完成版** `11e1622`（重切 `6ed29a2` → grant 後 `dcf68a6`）：unit4 最後一個合併；下一個是 unit5 spec。
- **cp-05 完成版** `85f56da`（重切 `c115a40` → grant 後 `981bf28`）：unit5 最後一個修正；下一個是 unit6 spec（#66）。
- **cp-06 完成版** `7028644`（重切 `7ab9507` → grant 後 `585d519`）：unit6 最後一個合併是 #75（`f0e54fa`），但訂閱 reset SQL（#79）在 unit7 spec（#78）之後才合併。#78 只加 spec 文件、#77 只更新 agent skills，不影響程式，所以把完成版切在 #79。之後的 #80（`a760d18`）內容與 #79 相同。
- **cp-07 完成版** `cd7d5b1`（重切 `49cc866` → grant 後 `ca53f47`）：unit7 最後一個合併是 #92（`df0fe2c`），#93 是 unit8 開始前的小 UI 修正，一併算進 cp-07，讓 cp-08 起始版等於 cp-07 完成版。
- **cp-08 完成版** `5883f8d`（重切 `30bf73a` → grant 後 `ecc892b`）：單元 8 真機驗收（2026-10-07）全部通過後的 `main`。
- **cp-09 完成版** `a77b641`（重切 `1e730c0` → grant 後 `ad7c64c`）：#99 合併，新增 cp 對照表、Rescue Kit 與 `docs/unit9/`。

## 2026-10 重切

**原因**：2026-10-14 的新 Spec 移除整個「追問」功能：點數改成「用 1 點解鎖 1 份自己的報告進階內容」，訂閱改成「有效期間內可看進階報告」。cp-01～cp-05 的完成版仍是舊的追問商業邏輯（次要區的追問輸入框、「本月可追問 10 次」等文案），cp-06 完成版與 `main` 才是新邏輯。為了讓錄課時每一個 cp 都對齊新 Spec，重切整條鏈。

**做法**：

- 舊鏈的每個 commit 保留（訊息、作者、日期不變）。在 cp-01、cp-02、cp-04、cp-05 的完成版位置各加一個修正 commit（`fix(cp-0N): …`），這四個 cp 的完成版 SHA 都因此改變，之後的 commit 全部重放，SHA 也跟著改。
- cp-06～cp-09 完成版的檔案內容與舊鏈完全相同（`git diff <舊 SHA> <新 SHA>` 為空），只有 SHA 不同。
- cp-03 沿用 cp-02 完成版，起始版與完成版是同一個 commit。
- 修正內容：次要區的追問輸入框改成鎖定的「用 1 點解鎖」按鈕（`slot-point-unlock`）；訂閱說明改成「…本月可以進階解鎖…」；三行模式說明對齊 cp-09；預覽 A／B／C／D 保留，C 態標「已用 1 點解鎖此報告（預覽）」、旁標「預覽：尚未扣點」。相關 docs 同步成新 Spec 的用語。
- cp-01 錄影畫面的文字不變：主按鈕「解鎖完整報告」與「即將開放」、點擊後的「解鎖即將開放，本版不收費。」、封條「未開封」、三個「密批封存」標題與 `LOCK_CAPTION`。

**舊 SHA**：舊鏈的每個 SHA 都建了 tag，命名為 `legacy/cp-NN-{start|done}-<舊 SHA>`，例如 `legacy/cp-01-done-eca1478`。舊 SHA 本身也是 `main` 的 first-parent commit，tag 不存在時直接用舊 SHA 即可追溯。

## 2026-11 US 檔案包與測試通知小工具

> 以下為當時的變更紀錄；分支 tip 與繼承關係可能已變更，現況及待確認事項以上方 2026-12-03 快照為準。

**US 檔案包（cp-04～cp-08）**：`cp-04-start`～`cp-08-start` 各比上一個 cp 的完成版多一個 commit（cp-04-start、cp-06-start 因補入提供品，各再多兩個 commit：補入與 README 標註；cp-07-start 分兩次補入，7-1、7-2 各兩個 commit，另有 PR #137 的 merge commit），內容是該單元規格（`docs/specs/*-unitN-*`）與**乾淨版** User Story（`docs/user-stories/ziwei-unitN-*/`：README 與各 US，驗收條件全未勾、不含驗收說明與完成狀態註記；`howto-*` 與重構計畫不放入，由對應 US 交付）。學員用這包搭配 AI 依序實作。單元 4 只放課程範圍內的 US-001～017、020、023，並在 README 註明；其餘單元放入該單元全部 US。**單元 4、單元 6、單元 7、單元 8 另有「提供品」**：US-001（`.env.example` 金流槽位與機密守門測試）、US-005（記憶體 fake 的 `orders`）、US-006／007（`lib/ecpay/check-mac.ts` 與測試）的成果已放在 cp-04-start，學員從 US-004 起做；`constants.ts`／`errors.ts` 的錯誤字串屬 US-011，由學員實作。這是「起始版 = 上一個 cp 完成版」的例外；**單元 6 的提供品**（2026-11-19 補入 cp-06-start，兩個 commit：補入與 README 標註）：US-001～007（方案表第三筆與 `.env.example` 的 `ECPAY_PERIOD_RETURN_URL`、訂閱表與 RPC 遷移、記憶體 fake 的訂閱表與內建 RPC、proxy 排除整段 `api/payments/ecpay/`）與 US-020～021（`scripts/ecpay-subscription-payload.mjs`），學員從 US-008 起做；US-016～019 本課略過；`howto-monthly-subscription.md` 與 `scripts/subscription-checkpoint/` 不放入 start，由講師在 cp-06-done 示範；**單元 7 的提供品**（2026-11-22 第一次補入 cp-07-start，兩個 commit：補入與 README 標註，PR #137）：US-001～012（notifications 與 admin_actions 遷移含 `service_role` grant、記憶體 fake 的兩張表、`lib/notifications/` 通知寫入 helper、`ClientBackURL` 帶訂單 id 與 `order_pending`、`lib/payments/mark-order-failed.ts`、兩支 Webhook 的 failed 終態與短路，Webhook route 只含到 US-012）與 US-015～017（單點解鎖與取消 Checkpoint 的通知），學員 7-1 從 US-013 與 US-018 起做；US-020、023 的畫面由講師在 cp-07-done 示範；7-2 用的 US-024～025（補償 API、處置原因推導、`ADMIN_USER_IDS` 白名單）於同日第二次補入（兩個 commit：補入與 README 標註），學員 7-2 做 US-026（管理者查詢頁）；`howto-post-payment-delivery.md` 與 `scripts/post-payment-checkpoint/` 不放入 start。補入後 cp-07-done、cp-08-start、cp-08-done、cp-09-done 同樣以 `-s ours` merge 依序接上，cp-09-start 指向新的 cp-08-done。PR #137 以 merge commit 合併，使 cp-07-start（`94fe496`）一度不是 cp-07-done 的祖先；第二次補入時一併修好，並改用直接 fast-forward 推送 cp-07-start，不再產生 merge commit（上表為修鏈後的 tip）。單元 6 補入後 cp-06-done 以 `-s ours` merge 接上新的 cp-06-start，cp-07-start 起每個 cp 也以同樣方式 merge 上一個完成版，樹與補入前完全相同、只有 SHA 不同，全程 fast-forward。**單元 8 的提供品**（2026-11-24 補入 cp-08-start，三個 commit：補入、帳號建置、README 標註；cp-08-start 與下面的 done、cp-09 都已直接推上遠端）：單元 8 全部 US 當提供品，學員以看課程影片與驗收為主。放入 13 列**學員版**驗測矩陣（取自實跑結果寫入前的版本：前 10 欄預填、後三欄與「選定模式紀錄」空白）、`docs/unit8/disposition-cards.md`、`scripts/unit8-checkpoint/` 的四支 fixture、`probe.mjs` 與測試，以及新增的 `create-checkpoint-users.sql`、`setup-accounts.md`（在學員自己的專案建出 `checkpoint.a～d` 與 ADMIN 登入帳號）；`howto-verification-matrix.md`、單元 8 playbook 與 `docs/unit8/live-acceptance-2026-10-07.md`（含答案）不放入。補入後 cp-08-done 以 `-s ours` merge 接上新的 cp-08-start，再 cherry-pick 帳號建置那個 commit（done 的樹只多這幾個檔案，矩陣仍是已填結果的版本），cp-09-start 指向新的 cp-08-done，cp-09-done 同樣以 `-s ours` 接上並 cherry-pick 該 commit。cp-09-start 仍等於 cp-08-done。cp-01～cp-03 的起始版尚未補自己單元的 US 檔案包。

**測試通知小工具**：`scripts/ecpay-notify-payload.mjs` 與其測試（PR #125）補進 cp-04-done，並以 backport 合併（PR #126～#130）補進 cp-05～cp-09，檔名與 cp-06 起的 `ecpay-subscription-payload.*` 不同，無衝突。

**當時的鏈接法（現況見上方待確認事項）**：為了讓每個 `cp-NN-start` 仍是 `cp-NN-done` 的祖先，各 cp 完成版是原完成版與該 cp 起始版的 merge commit，tree 與原完成版（含小工具者為 backport 版）相同；`cp-(N+1)-start` 以上一個完成版為父。全程 fast-forward，沒有改寫歷史。

## 每個 cp 需要的資料庫狀態

程式切回舊 cp 時，Supabase 的遷移必須至少套到該 cp。遷移只會新增，套到較新的版本通常不影響舊程式，但示範時以下表為準。

| cp | 需要的遷移（`supabase/migrations/`） |
| --- | --- |
| cp-01 | `20260905000000_create_reports.sql` |
| cp-02、cp-03 | 加 `20260913000000_create_profiles.sql` |
| cp-04 | 加 `20260918000000_create_orders.sql` |
| cp-05 | 加 `20260921000000_point_ledger_and_unlocks.sql`、`20260921000001_points_rpc.sql` |
| cp-06 | 加 `20260925000000_subscriptions.sql`、`20260925000001_subscriptions_rpc.sql` |
| cp-07～cp-09 | 加 `20260928000000_notifications_admin_actions.sql`（cp-08 起不再新增遷移） |

> **`service_role` 授權**：Supabase 自 2026-10-30 起，新專案（含 preview branch、`supabase db reset`）不再自動把新表的權限給 `service_role`。上表每支遷移的最後面都已明確 `grant` 伺服器端實際用到的最小權限（不含 `delete`）；`anon`／`authenticated` 的設定不變。已套用過舊版遷移的資料庫不會因為改檔而更新，需手動執行同樣的 `grant`（可重複執行）。`main` 見 #106；各 `cp-*` 分支見〈2026-10-30 service_role grants〉。

## 2026-10-30 service_role grants

**原因**：#106 只修了 `main`。課堂切到 `cp-*` 再 `supabase db reset` 仍會缺 `service_role` 權限。

**做法**：對每個有 migrations 的 `cp-*` tip 加一筆與 #106 同風格的 grant commit（只 grant 該 tip 已有的表；永不 grant `delete`），並加 scoped `service-role-grants.migration.test.ts`。曾共用同一 tip 的分支（例如 `cp-01-done`／`cp-02-start`）指向**同一個 commit 物件**，FF 合併後仍共用 tip。

**合併方式（為了讓上表 SHA 正確）**：

1. 每個 cp PR 請用 **fast-forward only**（不要 squash、不要 merge commit）：
   ```bash
   git fetch origin
   git checkout cp-04-done
   git merge --ff-only origin/cursor/cp-04-done-service-role-grants-b659
   git push origin cp-04-done
   ```
2. 若改用 GitHub UI 的 squash／create a merge commit，合併後 tip ≠ 上表 SHA，請再開 PR 把本檔改成實際 tip。
3. 當時表格記錄 **PR head SHA**（FF 後即為分支 tip）；目前表格是 2026-12-03 快照。可用 `git rev-parse --short=7 origin/cp-NN-done` 核對當前 tip。

## 每個 cp 的驗收入口與還原工具

| cp | 驗收入口 | 還原／重播工具 |
| --- | --- | --- |
| cp-01 | [`ziwei-unit1-mvp/README.md`](./user-stories/ziwei-unit1-mvp/README.md)、[`ziwei-unit2-commercial-entry/README.md`](./user-stories/ziwei-unit2-commercial-entry/README.md) | 環境變數 `MOCK_AI_MODE`：`valid`／`invalid-json`／`schema-missing-field`（改完重啟或 Redeploy） |
| cp-02、cp-03 | [`howto-controlled-unlock.md`](./user-stories/ziwei-unit3-membership/howto-controlled-unlock.md) | `scripts/grant-access.sh`（只用來看三態，不算付款） |
| cp-04 | [`howto-ecpay-sandbox.md`](./user-stories/ziwei-unit4-ecpay-sandbox-unlock/howto-ecpay-sandbox.md) §6 五類驗測 | 測試通知：`node scripts/ecpay-notify-payload.mjs --mtn <訂單編號>`（cp-04-done 起內建；cp-06 起另有 `scripts/ecpay-subscription-payload.mjs`，檔名不同、互不影響） |
| cp-05 | [`howto-points-pack.md`](./user-stories/ziwei-unit5-points-pack-unlock/howto-points-pack.md) | 固定 Payload：`--kind return --amount 49` |
| cp-06 | [`howto-monthly-subscription.md`](./user-stories/ziwei-unit6-monthly-subscription/howto-monthly-subscription.md) | `scripts/subscription-checkpoint/reset-checkpoint.sql`、`expire.sql`、`cancel.sql`；period payload |
| cp-07 | [`howto-post-payment-delivery.md`](./user-stories/ziwei-unit7-post-payment-delivery/howto-post-payment-delivery.md) | `scripts/post-payment-checkpoint/fixture-paid-no-credit.sql`、`mark-failed.sql` |
| cp-08 | [`howto-verification-matrix.md`](./user-stories/ziwei-unit8-verification-matrix/howto-verification-matrix.md)、[`unit8/verification-matrix.md`](./unit8/verification-matrix.md) | `scripts/unit8-checkpoint/` 四支 fixture＋`probe.mjs`＋帳號建置（`create-checkpoint-users.sql`、`setup-accounts.md`） |
| cp-09 | [`unit9/demo-script.md`](./unit9/demo-script.md)、[`unit9/gap-inventory.md`](./unit9/gap-inventory.md) | 同 cp-08（展示前跑 `reset-checkpoint.sql` 與 fixture） |

## 錄課時切分支

```bash
git fetch origin
git switch cp-04-start      # 學員跟做的起點
git switch cp-04-done       # 該單元做完的樣子
# 其他 cp 依上表類推；cp-03 的 start 與 done 是同一個 commit
```

舊鏈（重切前）的 SHA 才是 `main` 上的 commit：

```bash
git branch unit04-start 141bc26
git branch unit04-done  11e1622
```
