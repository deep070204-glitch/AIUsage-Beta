<p align="center"><img src="images/icon.png" width="96" alt="AI 用量監控圖示"></p>

# AI 用量監控 公測版

在 iPhone 上集中看 ChatGPT／Codex、Claude、Muse、Grok Bot 的用量，附主畫面和鎖定畫面小工具。

### 📩 TestFlight 連結和 IPA 請到粉專公測貼文留言領取

**需要 iOS 26 以上的 iPhone。** 有兩種裝法，選一種就好：

| 裝法 | 適合誰 | 要準備什麼 |
|---|---|---|
| **[TestFlight](#用-testflight-安裝)**（建議） | 大部分的人 | 不用側載、不用電腦，也不用每 7 天續簽。限 100 人，額滿就裝不了 |
| **[側載](#第-1-步選一套側載工具並安裝)** | 已經習慣側載，或 TestFlight 額滿的人 | 側載工具，大約 15–30 分鐘 |

已經裝了側載版、想換到 TestFlight 版的人，請看[從側載版搬到 TestFlight 版](#從側載版搬到-testflight-版)。

> **App 裡只有 Muse、Grok Bot 有人數限制。** ChatGPT／Codex 和 Claude 不限人數，裝好 App 登入就能用，不用申請。（TestFlight 的 100 人是安裝人數，跟這裡的名額分開算。）
>
> **要用 Muse 或 Grok Bot，先看這三條規則**
>
> 1. Muse 和 Grok Bot 共用 **100 個名額**，在 App 內按「同意並申請」，先到先得，裝好 App 不等於拿到名額。
> 2. 申請成功後 **24 小時內** 要讓 Bot 成功推送第一筆資料，否則名額會自動收回給下一位。推送過一次之後就不會因為久沒用被收回。
> 3. 公測期間 Muse、Grok Bot **每個服務只能連一個帳號**；一支手機只占一個名額（兩個服務都連也算一個）。

**目錄：** [準備](#準備) · [TestFlight 安裝](#用-testflight-安裝) · [1 側載工具](#第-1-步選一套側載工具並安裝) · [2 安裝](#第-2-步用側載工具安裝-app) · [3 申請資格](#第-3-步在-app-裡申請測試資格) · [4 設定 Bot](#第-4-步把推送資料設定到你的-bot) · [5 小工具](#第-5-步加上桌面小工具可選) · [搬到 TestFlight 版](#從側載版搬到-testflight-版) · [遇到問題](#遇到問題怎麼辦)

## 準備

- iPhone，**iOS 26 以上**
- 用 TestFlight 安裝：手機上原本登入 App Store 的 Apple ID 就可以，不用另外準備
- 用側載安裝：一組 Apple ID（免費的就可以，**建議另外申請一組小號**，不要用主要帳號）
- 用側載安裝：一套側載工具，見第 1 步。iOS 27 以上不用電腦；iOS 26 第一次配對需要一台電腦
- 想看 Muse 或 Grok Bot 用量的人：已經在用的 Muse 或 Grok Bot（擇一即可）。**只有這兩個有人數限制**，只用 ChatGPT／Codex 或 Claude 的人不用準備

## 用 TestFlight 安裝

TestFlight 是 Apple 官方的測試版安裝 App。用這個方式**不用做第 1、2 步**。

1. 到 App Store 搜尋並安裝 Apple 的「**TestFlight**」。
2. 到粉專公測貼文留言，領取 TestFlight 連結。
3. 用 iPhone 打開連結，在 TestFlight 裡按「**接受**」，再按「**安裝**」。如果在 Facebook 或 Messenger 裡面按了沒反應，請選「在 Safari 開啟」。
4. 裝好後，只用 ChatGPT／Codex 或 Claude 的人，打開 App →「新增帳號」登入就能用；要用 Muse 或 Grok Bot 的人，接著做[第 3 步](#第-3-步在-app-裡申請測試資格)。**之前在側載版連過 Muse 或 Grok Bot 的人不要重新申請**，請用[轉移碼搬過來](#從側載版搬到-testflight-版)。

TestFlight 的每一版最多用 90 天，到期前請在 TestFlight 裡更新到新版。

## 第 1 步：選一套側載工具並安裝

（用 TestFlight 安裝的人跳過第 1、2 步。）

AltLoad、iLoader X、BariStore 都用你自己的免費 Apple ID 簽名，**依 iOS 版本選一套就好**，不用全部裝。

| 工具 | iOS 26 | iOS 27 以上 | 特色 |
|---|---|---|---|
| AltLoad | 可以，第一次配對要電腦 | 可以，不用電腦 | 安裝管道多，搭配 WireGuard |
| iLoader X | 可以，第一次配對要電腦 | 可以，不用電腦 | VPN 選擇多：Clash Mi／WireGuard，也能用 Node.js Lab |
| BariStore | 不支援 | 可以，不用電腦 | 本身不占 3 個側載名額，搭配 a-Shell mini + Clash Mi |
| Seal | 請看它自己的說明 | 請看它自己的說明 | 桌面小工具能不能正常顯示，請自行測試 |

已經在用 SideStore 的人可以繼續用，不必換。

**詳細安裝步驟：** 到粉專[「免電腦安裝側載續簽工具」那篇貼文](https://m.facebook.com/story.php?story_fbid=pfbid02fA47bxGepM28Yw2GpuGM97iw8GYwjwGn97FFwwB7HhCgDtK4XbTwr3LoXKhCiEECl&id=100064335443368)，留言你要的工具名稱（AltLoad／iLoader X／BariStore），就會收到繁中教學。

**小工具要能用，請注意這三點：**

- 安裝本 App 時要用**你自己的 Apple ID 簽名**，不要用企業憑證或共用憑證簽，不然小工具讀不到資料。工具本身用什麼方式裝都沒關係。
- **不要把本 App 裝進 LiveContainer**，裝在裡面小工具不能用。
- 工具如果問到 App ID，讓 App 和小工具各用自己的 App ID，不要合併成一個，也不要移除擴充功能。

照上面做，小工具還是沒顯示或不更新的話，請到粉專回報你用的是哪一套工具和 iOS 版本，幫我們確認。

免費 Apple ID 的限制，先知道比較不會嚇到：

- 用免費 Apple ID 安裝的 App **每 7 天要續簽一次**。AltLoad、iLoader X、BariStore 都能自動續簽，設定方式看各工具的教學；Seal 請看它自己的說明；到期前記得確認有續簽成功。
- 同時只能啟用 **3 個** 自行安裝的 App。AltLoad、iLoader X、SideStore 本身各占 1 個，BariStore 不占。本 App 附有桌面小工具，會多用掉一個 App ID，如果出現數量上限的錯誤，先停用其他側載的 App。

## 第 2 步：用側載工具安裝 App

1. 打開你裝的側載工具，匯入從粉專領到的 IPA 檔（在哪裡按看該工具的教學），簽名方式選 **Apple ID**。
2. 等它安裝完成。第一次安裝如果打不開，到「設定 → 一般 → VPN 與裝置管理」信任你的 Apple ID。
3. 回到主畫面就會看到「AI 用量監控」。

## 第 3 步：在 App 裡申請測試資格

**只有 Muse 和 Grok Bot 要做第 3、4 步。** 只用 ChatGPT／Codex 或 Claude 的人，打開 App →「新增帳號」登入就能用，可以直接跳到[第 5 步](#第-5-步加上桌面小工具可選)。

1. 打開 App → 「新增帳號」→ 選 **Muse** 或 **Grok Bot**。
2. 看完會傳到伺服器的資料說明，按「**同意並申請**」（舊版 App 的按鈕叫「申請測試資格」）。
3. 看到的結果：
   - 成功：畫面會出現推送網址和推送令牌，**從這一刻開始算 24 小時**。
   - 「測試申請尚未開放」：目前暫停申請，請等粉專公告。
   - 「本輪測試名額已滿」：100 個名額已經額滿，請等下一輪。ChatGPT／Codex 和 Claude 照樣可以用。
   - 「申請次數過多，請稍後再試」：等 10 分鐘再按。
   - 「公測期間每個服務只能連一個帳號」：這個服務你已經連過了。

## 第 4 步：把推送資料設定到你的 Bot

最省事的做法：把下面那段話連同你的推送網址、令牌一起貼給 ChatGPT、Claude 或 Gemini，讓 AI 一步步帶你設定。不用自己看懂技術規格。

1. 在 App 的 Muse／Grok Bot 頁面按「**複製推送網址**」，先貼到備忘錄；再打開「**顯示推送令牌**」，按「**複製推送令牌**」，也貼到備忘錄。
2. 複製下面整段（右上角有複製按鈕），把括號裡的地方換成你的資料，貼給 AI。
3. 照 AI 的說明設定，最後請它教你手動送一筆測試。
4. App 畫面從「等待 Muse 推送」或「等待 Grok Bot 推送」變成顯示額度，就完成了。可以按「檢查連線」確認。

```text
我想讓我的 Bot 把 AI 用量推送到 iPhone 上的「AI 用量監控」App，請一步一步帶我設定。我不太懂程式，請用簡單的方式說明，每次只給一步，等我回覆再繼續。

我的服務：（Muse 或 Grok Bot，擇一）
我的 Bot 用什麼做、在哪裡執行：（例如 Telegram Bot、Discord Bot、自己的電腦、雲端主機；不清楚就寫「不清楚」）
推送網址：（貼上）
推送令牌：（貼上；不想給 AI 看就寫「我自己填」）

推送規格：
- 方法：POST 到推送網址
- 標頭：Authorization: Bearer <推送令牌>、Content-Type: application/json
- 內容是 JSON，每個欄位都要有，讀不到的值填 null，不要刪掉欄位：
  Muse：{"provider":"muse","plan":"方案名稱","sampled_at":"2026-12-20T10:00:00+08:00","reset_at":"2026-12-27T00:00:00+08:00","used_percent":35,"remaining_percent":65}
  Grok Bot：{"provider":"grok_bot","plan":"方案名稱","sampled_at":"2026-12-20T10:00:00+08:00","reset_at":"2026-12-27T00:00:00+08:00","used_percent":35,"used_percent_lt":null,"remaining_percent":65}
- 規則：
  - plan 不能空白，最多 64 個字
  - used_percent、remaining_percent 是 0 到 100 的數字，兩個都有值時相加要等於 100
  - 時間要含時區（例如 +08:00）；sampled_at 是讀取用量的時間，不能晚於現在；reset_at 不知道就填 null
  - Grok Bot 只有畫面顯示「小於 1%」這類情況時，used_percent 填 null，used_percent_lt 填那個數字（例如 1）
  - 每 10 分鐘最多送一筆新資料，太頻繁會回 429（too_frequent）；重送同一筆（同一個 sampled_at）沒關係
- 回應：204 是成功；401 是令牌錯誤或沒帶；400 是 JSON 格式或欄位不對

請先問我需要的資訊，再告訴我要在哪裡、怎麼設定，最後教我送一筆測試確認成功。
```

> **推送令牌等同密碼。** 只貼在你自己和 AI 的私人對話裡，不要貼在留言、社團或任何公開的地方；截圖問問題前請先遮住令牌。萬一不小心公開了，到 App 按「取消連結」再重新申請，就會換一組新的令牌（名額已滿時可能申請不到，請盡快處理）。

## 第 5 步：加上桌面小工具（可選）

長按主畫面空白處 →「＋」→ 搜尋「AI 用量監控」→ 選尺寸 → 加入後長按小工具「編輯小工具」，選要顯示的帳號。

## 從側載版搬到 TestFlight 版

兩個 App 是分開的，可以同時裝在手機上，名稱也一樣，操作時別弄混。**搬完並確認正常之前，不要刪掉側載版。**

| 項目 | 會不會搬過去 |
|---|---|
| Muse、Grok Bot 的連線和名額 | 會，用轉移碼搬，Bot 不用重新設定 |
| ChatGPT／Codex、Claude | 不會，在新的 App 重新登入 |
| 舊的用量圖表記錄 | 不會 |
| 桌面小工具 | 不會，重新加一次 |

1. **確認側載版夠新。** 兩邊都要是 **1.3（46）** 以上。打開側載版的「新增帳號」，最下面有「**轉移 Muse／Grok Bot**」就可以；沒有的話，到粉專公測貼文留言重新領取 IPA，直接蓋過去安裝，不要先刪舊的。
2. 照[上面的步驟](#用-testflight-安裝)裝好 TestFlight 版，**先不要在裡面申請 Muse 或 Grok Bot**。
3. 打開**側載版** →「新增帳號」→「**轉移 Muse／Grok Bot**」→ 按「**產生轉移碼**」→ 按「**複製轉移碼**」。
4. **15 分鐘內**打開 **TestFlight 版** →「新增帳號」→「**轉移 Muse／Grok Bot**」→ 在「搬進這個 App」貼上轉移碼 → 按「**開始轉移**」。
5. 看到「**轉移完成，Bot 不用重新設定。**」就搬好了。側載版裡的 Muse 和 Grok Bot 會移除，這是正常的。
6. 在 TestFlight 版重新登入 ChatGPT／Codex、Claude，並照[第 5 步](#第-5-步加上桌面小工具可選)重新加小工具。
7. 等 Bot 下一次推送，確認 TestFlight 版的用量有更新，再刪掉側載版和它的小工具。

只用 ChatGPT／Codex 或 Claude 的人不需要轉移碼，做第 2、6 步就好。

轉移碼只能用一次，不要給別人。**搬之前不要在側載版按「取消連結」**，那樣會放掉名額。

## 遇到問題怎麼辦

### 側載工具登入或安裝失敗

這是最常卡住的地方，原因多半在側載工具和 Apple 伺服器之間，不是你的帳號壞了。最常見的幾個：

- **配對或連線錯誤**（例如找不到裝置、無法連線）：確認工具要求的 VPN（Clash Mi、WireGuard 或 LocalDevVPN）有連上，配對時用 Wi-Fi。iOS 26 還是不行，照教學用電腦重新產生配對檔。
- **登入 Apple ID 失敗、錯誤 503 或 -80045**：常見原因是短時間內嘗試登入太多次。先**等 10–15 分鐘**再試，或更新到工具的最新版。
- **（BariStore）做到一半停住**：a-Shell mini 要留在前景，Clash Mi 要保持連線。
- **App 數量上限**：見第 1 步，先停用其他側載的 App。
- **說 iOS 版本太舊**：本 App 需要 iOS 26 以上，請先更新系統。

### 其他錯誤：截圖問 AI

大部分錯誤只要把**報錯畫面截圖**丟給 ChatGPT、Claude 或 Gemini，通常都能給出解法。

**截圖前請先遮住 Apple ID、電子郵件、電話、推送令牌這些個人資料。**

可以直接複製這段一起貼上：

```text
我在 iPhone 用（AltLoad／iLoader X／BariStore／Seal／SideStore，填你用的）側載 App，遇到截圖裡的錯誤。
我的 iPhone 型號：（填）
iOS 版本：（填，到 設定 > 一般 > 關於本機 查看）
側載工具版本：（填）
我是用免費 Apple ID。
我做到哪一步出錯：（例如 登入 Apple ID／安裝 IPA／重新簽署）
請告訴我可能的原因，以及一步一步的解決方法。
```

### App 裡的訊息

- 「**連線已收回，可重新申請**」：24 小時內沒有成功推送第一筆，名額已收回。名額還有剩的話可以再按一次「同意並申請」。
- 一直停在「等待 … 推送」：把 Bot 收到的錯誤訊息或回應代碼（先遮住令牌）貼回第 4 步那段 AI 對話，請它幫你查。最常見的是網址、令牌沒貼完整，或 JSON 少了欄位。
- 「**轉移 Muse／Grok Bot**」：從側載版搬到 TestFlight 版時用的，見[搬家步驟](#從側載版搬到-testflight-版)。
- 「**轉移碼錯誤或已過期，請重新產生**」：超過 15 分鐘或貼錯了，回側載版按「重新產生」。
- 「**這組轉移碼已經用過**」：每組只能用一次。如果 TestFlight 版已經看得到 Muse 或 Grok Bot，就是搬好了。
- 「**請在另一個 App 輸入這組轉移碼**」：你在產生轉移碼的同一個 App 輸入了，請打開 TestFlight 版再輸入。
- 「**這個 App 已經連了同一個服務，請先取消連結再轉移**」：TestFlight 版已經申請過同一個服務，先在 **TestFlight 版**按「取消連結」，再輸入轉移碼。
- 「**連線已轉移到另一個 App，或已收回**」：搬完之後在側載版看到這句是正常的。
- 想退出測試：在 App 的帳號頁按「取消連結」，名額會讓給其他人。

## 授權與聲明

本 App 由 [IPJ](https://www.instagram.com/ipj_tw/) 修改自 Georgios Stavropoulos 的 [AI Usage Limits](https://github.com/stavrop/ai-usage-limits)，依 Apache License 2.0 授權，見 [LICENSE](LICENSE) 與 [NOTICE](NOTICE)。本版本並非上游作者發布，與各 AI 服務的官方公司無關。

App 會用到哪些資料、存在哪裡、怎麼刪除，見[隱私權政策](PRIVACY.md)。
