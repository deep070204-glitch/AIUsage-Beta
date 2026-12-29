# AI 用量監控 隱私權政策

更新日期：2026-12-30 ｜ [English](#english)

本 App 由 IPJ 開發與維護。我們不投放廣告、不使用分析工具、不追蹤你，也不出售資料。

## 1. 只存在你手機上的資料

- ChatGPT / Codex 與 Claude 的登入憑證，存放在 iOS Keychain。App 不會取得你的密碼。
- 登入帳號的信箱或名稱，用來分辨多個帳號。
- 用量數字、最多 30 天的用量紀錄，以及你的 App 設定。

## 2. App 會連線的服務

- ChatGPT / Codex 與 Claude：手機直接連到 OpenAI 或 Anthropic 登入並讀取用量，不經過我們的伺服器。
- Claude 服務狀態：開啟該頁面時，會讀取 Anthropic 的公開狀態頁。
- 你與這些服務之間的資料，適用各服務自己的隱私權政策。

## 3. 使用 Muse 或 Grok Bot 時，我們會收到的資料

只有你主動申請連線後，才會有以下資料：

- 隨機產生的安裝識別碼與申請時間，用來限制重複申請。
- 連線令牌與測試者識別碼的雜湊值，用來確認身分和名額。我們不保存令牌原文。
- 你使用轉移碼把連線搬到另一個 App 時，一份加密的連線資料與轉移碼的雜湊值。解密需要轉移碼，而轉移碼不會傳給我們。
- 你的 Bot 傳來的方案名稱、用量百分比、重置時間與採樣時間，以及我們收到的時間。

我們不會收到你的姓名、信箱、密碼、對話內容或提示詞。資料只用於顯示用量和管理公測名額。

## 4. 資料存放與第三方

上述資料存放在 Supabase 位於日本東京的資料庫。Supabase 代我們處理資料，也可能為了安全與維運，在系統日誌中記錄 IP 位址等連線資訊。我們要求代為處理資料的服務商提供與本政策同等的保護，除此之外不會分享你的資料。

## 5. 保存多久

- 申請紀錄超過 10 分鐘後，會在下一次有人申請時清除。
- 用量紀錄超過 30 天後，會在下一次有人申請時清除，但每個連線會保留最新一筆。
- 申請後 24 小時內沒有收到第一筆用量，名額與連線會收回並刪除。
- 你取消連線時，伺服器上的該連線與用量紀錄會立即刪除。
- 轉移資料在產生後 15 分鐘失效，完成轉移時會再保留 15 分鐘供重試，失效後在下一次有人使用轉移碼時刪除。

## 6. 如何刪除資料或撤回同意

- 移除單一帳號：在帳號頁移除，或在 Muse / Grok Bot 頁面點「取消連結」。
- 全部清除：設定 → 資料管理 → 清除所有資料。這會刪除手機上的帳號與用量，並刪除伺服器上的連線與用量紀錄。
- 只刪除 App 不會取消伺服器上的連線，iOS 也可能保留 Keychain 資料，請先執行「清除所有資料」。
- 清除後，手機可能保留一組隨機的測試者識別碼，它不含個人資料。
- 你也可以到 OpenAI 或 Anthropic 的帳號設定撤銷授權。

## 7. TestFlight

使用 TestFlight 時，Apple 會提供我們當機紀錄、裝置型號、iOS 版本，以及你主動送出的截圖與意見。這些資料由 Apple 依其隱私權政策處理。

## 8. 兒童

本 App 並非為兒童設計，我們不會刻意蒐集兒童的個人資料。

## 9. 變更與聯絡

政策變更時，我們會更新本頁與日期。如有問題或想刪除資料，請聯絡：ipj.tw2010@gmail.com，或 Instagram [@ipj_tw](https://www.instagram.com/ipj_tw/)。

---

<a id="english"></a>

# AI Usage Monitor Privacy Policy

Last updated: December 30, 2026

This app is developed and maintained by IPJ. We show no ads, use no analytics tools, do not track you and do not sell data.

## 1. Data kept only on your phone

- Sign-in tokens for ChatGPT / Codex and Claude, stored in the iOS Keychain. The app never receives your password.
- The email or name of each signed-in account, used to tell accounts apart.
- Usage figures, up to 30 days of usage history, and your app settings.

## 2. Services the app connects to

- ChatGPT / Codex and Claude: your phone connects directly to OpenAI or Anthropic to sign in and read usage. This does not pass through our server.
- Claude service status: opening that page reads Anthropic’s public status page.
- Each service’s own privacy policy applies to the data you exchange with it.

## 3. Data we receive when you use Muse or Grok Bot

We receive the following only after you request a connection:

- A random install ID and the request time, used to limit repeated requests.
- Hashes of your connection tokens and tester ID, used to verify access and manage beta places. We do not store the tokens themselves.
- When you move a connection to another app with a transfer code: an encrypted copy of the connection details and a hash of the code. Decryption needs the code, which is never sent to us.
- The plan name, usage percentages, reset time and sample time sent by your bot, and the time we received them.

We do not receive your name, email, password, conversations or prompts. We use this data only to show your usage and manage beta places.

## 4. Storage and third parties

This data is stored in a Supabase database in Tokyo, Japan. Supabase processes it for us and may record connection details such as IP addresses in system logs for security and operations. We require service providers that process data for us to protect it to the same standard as this policy. We do not share your data with anyone else.

## 5. How long we keep it

- Request records older than 10 minutes are cleared the next time anyone requests access.
- Usage records older than 30 days are cleared the next time anyone requests access, except the latest record of each connection.
- If no usage arrives within 24 hours of your request, the place and connection are reclaimed and deleted.
- When you disconnect, that connection and its usage records are deleted from our server immediately.
- Transfer data expires 15 minutes after the code is created. A completed transfer is kept for 15 more minutes to allow a retry. Expired data is deleted the next time anyone uses a transfer code.

## 6. Deleting data and withdrawing consent

- One account: remove it in the Accounts tab, or tap Disconnect on the Muse or Grok Bot page.
- Everything: Settings > Data Management > Erase All Data. This deletes accounts and usage on the phone, and your connections and usage records on our server.
- Deleting the app alone does not remove a server connection, and iOS may keep Keychain data. Use Erase All Data first.
- A random tester ID may remain on the phone after erasing. It contains no personal information.
- You can also revoke access in your OpenAI or Anthropic account settings.

## 7. TestFlight

When you use TestFlight, Apple gives us crash logs, device model, iOS version, and any screenshots or feedback you send. Apple handles this data under its own privacy policy.

## 8. Children

This app is not designed for children, and we do not knowingly collect their personal data.

## 9. Changes and contact

We will update this page and its date when the policy changes. For questions or deletion requests, contact ipj.tw2010@gmail.com or Instagram [@ipj_tw](https://www.instagram.com/ipj_tw/).
