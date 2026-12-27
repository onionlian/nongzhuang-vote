# 濃妝投票所

惡搞版縣市長選舉小遊戲，反轉自 [留白投票所](https://blindvote.app)：遮住名字與政見，分四輪只看政黨、口號、外表、競選照，最後開票。投票請認真看政見。

- 網址：https://onininon.com/nongzhuang-vote/
- `index.html`：整個遊戲（單一檔案）
- `img/`：外表與競選照，檔名 `{縣市}-{號次}-look.webp`、`{縣市}-{號次}-poster.webp`；競選照輪替版加 `-2`，並在 `index.html` 的 `POSTER_ALTS` 登記
- `worker/index.js`：統計 API（D1 資料庫 `nongzhuang-vote`）

## 搜尋收錄

只有主頁給搜尋引擎收錄。22 個縣市頁內容幾乎一樣，建置時設成 `noindex,follow`、不放進 sitemap（2026-12-27，AdSense「缺乏價值的內容」改善）；網址和分享預覽照常能用。

## 統計

- 每局開票時送出四輪選擇，只存加總票數，不存個人資料。
- 依選罷法第 53 條，2026-11-18 00:00 到 11-28 16:00（台北時間）公開頁面只顯示局數。
- 投票送出有 reCAPTCHA v3（隱形，沒有勾選框；防灌票的安全機制，不走 Cookie 同意，但不在進頁面時載入，開票送統計那一刻才載入 `api.js` 取 token，最多等 8 秒，取不到就送空 token、Worker 拒收這票、統計照常顯示）：`index.html` 的 `RECAPTCHA_SITE_KEY` 填 site key，Worker secret 設 `npx wrangler secret put RECAPTCHA_SECRET`。分數低於 0.5、action 不是 `vote` 或網域不符就不寫入；沒設 secret 時不驗。
- 禁止期間要看完整數字，直接查 D1：`npx wrangler d1 execute nongzhuang-vote --remote --command "SELECT * FROM tally WHERE county='taipei'"`

## 隱私（GDPR，2026-12-04）

- Google Analytics 和 Google Fonts（Noto Sans/Serif TC）只在 onininon.com、而且玩家在主站共用的同意橫幅（`/account/consent.js`）按「同意」之後才載入；同意前不連 Google，字型用 `--display`／`--body` 後面的系統中文字型。不要再加靜態的 Google Fonts `<link>`、preconnect 或 gtag。
- 頁尾有「隱私權政策」（https://onininon.com/privacy/）和「Cookie／分析設定」（重開同意橫幅，沒有 consent.js 時隱藏），reCAPTCHA 的 Google 說明文字保留。
- 限流表 `limits` 存 `SHA-256(nzv:日期:IP)` 前 12 bytes，每次投票有 2% 機率順手刪掉 48 小時前的列。

## 部署

推到 `release` 分支，Cloudflare Workers Builds 跑 `scripts/cf-deploy.sh`。本機試跑：`DRY_RUN=1 scripts/cf-deploy.sh`。
