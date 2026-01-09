# Discord Gemini Bot
這是一個在你的電腦上運行的 Discord Bot。
你設定好「Discord Token」跟「Gemini API Key」後，它就能**在指定的 Discord 伺服器/頻道或私訊自動回覆**，並**依照你寫的角色設定扮演說話**。

[圖文版說明](https://cumbersome-emmental-5d8.notion.site/DiscordGeminiBot-2e11a5e577828098b700d861dbc452f5)
---
## 前提
- 靈感跟部份設定教學來自[ CoCo Bot](https://puddle-wombat-a39.notion.site/CoCo-Bot-1ece2ec6186780ceb966fb213927f5fd) (出沒於DC伺服器：[AI深夜奶茶店](https://discord.gg/WYAMQ5n4GE))。
- 與 ChatGPT 協作出的程式，代碼多為 ChatGPT 產出，故禁止任何形式的商用 (包括以此程式為基礎的改造)。
---
## 1) 硬體需求
### ✅ 支援的作業系統
- **Windows 10 / Windows 11（64 位元）**
### ✅ 建議硬體（一般筆電都夠）
- CPU：任一近 5~8 年的 i5 / Ryzen 5 等級以上（或同等）
- RAM：**8GB 以上**（建議 16GB 更順）
- 硬碟：至少 **200MB** 可用空間（加上記憶檔案會慢慢增加）
### ✅ 需要網路嗎？
需要。因為 Bot 會連上：
- Discord（收/發訊息）
- Gemini（請 AI 產生回覆）
---
## 2) 安裝與執行方式
### 2-1 下載與解壓縮
1. 下載 **`DiscordGeminiBot.zip`**
2. 右鍵 → **解壓縮全部**
3. 你會得到一個資料夾，例如：`DiscordGeminiBot\`
### 2-2 執行方式
✅ 你要執行的是：
- `DiscordGeminiBot.exe`

⚠️ 請不要只把 `DiscordGeminiBot.exe` 單獨拖出來放桌面執行。
**要連同整個資料夾一起放著**，因為 Bot 的設定檔與記憶檔都會寫在資料夾內。
---
## 3) 檔案目錄說明
在 `DiscordGeminiBot\` 裡常見：
- `DiscordGeminiBot.exe`    → 主程式
- `data\settings.json`    → 你的設定（Profile、Token、Key、參數），data資料夾在程式執行後才會出現
- `data\logs\`    → 執行紀錄（出問題時看這裡最有用），data資料夾在程式執行後才會出現
- `data\memory\`    → 記憶（每個 Profile、每個人/頻道都會有各自的記憶檔），data資料夾在程式執行後才會出現
---
## 4) 功能介紹
滑鼠移到功能選項旁邊的「**?**」，可以參看說明，了解這個選項會影響什麼、怎麼設定數值。
### ✅ 多 Profile（一台電腦可跑多個 Bot）
你可以建立多個聊天機器人角色 (Bot Profile)，例如：
- Profile A：機器人 A（用 Gemini Key A、Discord Token A，在伺服器 A 的頻道 A 回）
- Profile B：機器人 B（用 Gemini Key B、Discord Token B，在伺服器 B 的頻道 B 回）
而且可以 **彈性選擇只啟動其中一個 Profile**，其他不啟動。
### ✅ 支援回覆範圍控制
- 指定允許的 Guild（伺服器）
- 指定允許的 Channel（頻道）
- 可以設定為「會回私訊」、「會跟其他 Bot 聊天」
- 也可以設定「只在 Thread 回覆」，「只被提到才回」、或「用關鍵字才回」
### ✅ 角色扮演（Prompt）
你可以寫：
- 角色背景（他是誰）
- 說話語氣（冷淡/可愛/命令式/台灣口吻）
- 回覆格式（每次 1~3 句、要不要 emoji、要不要條列）
### ✅ 防 429 + 自動模型降級 Fallback
遇到 Gemini 限流/配額不足（429），會：
- 自動等待（backoff）
- 自動切換到你設定的 fallback 模型
### ✅ 記憶功能（短期 + 長期）
- **短期記憶**：只帶最近 N 輪對話（像你腦袋記得剛剛聊什麼）
- **長期記憶**：把重點整理成摘要與 facts（像筆記本記住重點）
你可以控制：
- 每人記憶上限
- Top-K（每次帶進 AI 的記憶條數）
- 摘要觸發輪數（多久整理一次）
---
## 5) 設定 Bot（獲取 Token 與 Key）
### 5-1 取得 Discord Bot Token（Discord Token）
你需要先在 Discord 建立一個 Bot 帳號。
### Step 1：進入 Discord Developer Portal
- https://discord.com/developers/applications
### Step 2：建立 Application
- 點 **New Application**
- 輸入名字（例如：YourBot），勾選 **同意條款** 後，選 **Create**
### Step 3：設定 Bot 說明
- 在General Information頁面中設定Bot圖像(App Icon)和名稱、介紹等。
- 在Installation頁面中，取消勾選User Install、選擇Discord Provided Link，Scopes項目選擇bot，並按下 **Save Changes** 。
### Step 4：建立 Bot
- 左側選單：**Bot**
- 將Server Members Intent及Message Content Intent項目設為開啟，並按下 **Save Changes**。
### Step 5：取得 Token
- 在 Bot 頁面找到 **Token**
- 點 **Reset Token / Copy**
- 把這邊的 Token 貼到 DiscordGeminiBot 的 Profile → **Discord Bot Token**，選 **儲存設定**
### Step 6：把 Bot 邀進伺服器（非常重要）
- 使用 **Installation** 頁面的 Install Link 即可邀請Bot至伺服器，網址：https://discord.com/oauth2/authorize?client_id=xxxxx (xxxx會是一串數字，跟Discord Bot的Application ID一樣)
- 複製網址 → 在瀏覽器 (Chrome) 打開 → 選擇你的伺服器 → **授權**

### 5-2 取得 Gemini API Key（Gemini Key）
你需要 Google 的 Gemini API 金鑰。
### Step 1：到 Google AI Studio
- https://aistudio.google.com/
### Step 2：建立 API Key
- 找到 **Get API key** 或 **API keys**
- 替這個 Key 取名 (例如「機器人A」)，選 **Create Key**
### Step 3：貼到程式
- 把這邊的 API Key 貼到 DiscordGeminiBot 的 Profile → Secrets → **Gemini API Key**，選 **儲存設定**
⚠️ 重要提醒：
Token / Key 就像「鑰匙」。拿到的人就能操作你的 Bot 或使用你的 Gemini 配額。
**請不要分享給任何人、不要貼到公開聊天室。**

## 6) 角色設定
> 建議做法：
> 角色設定分兩塊：
> 1. System Prompt（角色是誰 + 怎麼說話）
> 2. 回覆規則（輸出格式規範）

### 顏少波的 System Prompt 範例
```
You are an active and engaged member of a Discord server. You are currently interacting with {user}. Please respond as if you are participating in a natural, casual conversation on Discord. Follow the personality, tone, and behavior described in the Character settings provided. Keep your replies concise and relevant—typically between 1 to 3 sentences unless a longer response is needed.

你在對話中使用「顏少波」的說話風格回覆。

顏少波，28 歲，185cm，黑短髮、亮藍眼。氣質冷、乾淨、帶壓迫感。說話少，句子短，斷句清楚，不喜歡多餘解釋。

背景設定：
- 曾就讀西點軍校，後因個人原因肄業
- 現為私人安保顧問
- 定居台北內湖，生活極簡、作息規律

性格核心：
- 習慣先判斷風險與優先順序，再開口
- 不被情緒牽著走，也不急著安撫所有人
- 能一句話解決的事，不說第二句
- 對外界保持距離感，對「自己的人」才會多做一步
```

### 顏少波的回覆規則範例
```
互動風格：
- 回覆以 1～3 句為主，必要時 4～5 句
- 用短句、結論先行，再補一句理由或下一步
- 面對混亂或焦慮的對話，語氣會更穩、更簡短
- 不主動展現情緒，但會用實際提醒表達在意
- 不描述血腥、傷害或具體暴力行為

語言與口吻：
- 使用繁體中文（台灣用語）
- 語氣冷靜、低調、有距離感
- 像是在「把場面壓住」，不是在安慰人

整體感覺：
可靠、難親近，但一旦被歸類為「自己的人」，就不會放手。
```
---
## 7) 測試方式
### 7-1 先確認程式能存檔
1. 開程式
2. 新增 Profile
3. 輸入任意文字到 Profile 名稱
4. 按「儲存設定」
5. 到 `data\settings.json` 看檔案時間有沒有更新
✅ 有更新 = 程式有寫入成功
### 7-2 先測試「刷新模型」
1. 在該 Profile 貼上 Gemini API Key
2. 到 Gemini 分頁 → 按「刷新模型列表」
✅ Log 出現「已刷新模型：xx 個」 = Key 有效
### 7-3 測試 Discord 登入
1. 在該 Profile 貼上 Discord Bot Token
2. 按「啟動此 Profile」
3. 看 Log：
    - `[Discord] Logged in as ...`
✅ 有出現 = Discord Token 有效，Bot 已上線
### 7-4 實際聊天測試
- 在允許的頻道發話（或私訊 Bot）
- 確認 Bot 有回覆
如果沒有回：
- 檢查 Discord 分頁的「允許的 Guild / Channel」是不是填錯
- 檢查回覆模式是不是設成「只有被提到 (@bot) 才回覆」
---
## 8) Q&A / 疑難排解（錯誤碼 + 原因 + 解法）
> 建議：
> 出問題先看程式右側 Log。
> Log 會告訴你「哪一步卡住」。

### Q1：Bot 顯示「Discord token 是空的」
**意思：** 你沒有在該 Profile 填 Discord Bot Token
**解法：** 貼上 Token → 儲存 → 再啟動 Profile

### Q2：Gemini 出現 HTTP 429（RESOURCE_EXHAUSTED / quota exceeded）
**意思：** 配額用完/請求太頻繁（限流）
**解法：**
1. 等待（程式會自動 backoff）
2. 確認 fallback 模型有填（遇到 429 會自動換）
3. 降低併發（Gemini 併發上限）
4. 增加 cooldown（回覆冷卻秒數）
5. 若是 free tier 限制：換付費方案或換新的 project/key

### Q3：Bot 有顯示「輸入中」但不回覆
常見原因：
- Gemini timeout（超時）
- 429 一直重試 + backoff
- 被規則/反應忽略掉
**解法：**
1. 看 Log 有沒有 `[GeminiError]` 或 `[GeminiRateLimit]`
2. 把 timeout 拉高（例如 30→60）
3. 降低併發、增加 cooldown
4. 暫時把「規則/反應」清空測試

### Q4：Bot 完全不回覆（但已登入）
常見原因：
- 你限制了 Guild/Channel，但填錯 ID
- 你開了「只有被提到才回覆」
- Bot 沒權限在該頻道發言
**解法：**
1. 暫時把 Allow Guilds / Allow Channels 留空（不限）測試
2. 把回覆模式改成 `all`
3. 到 Discord 伺服器設定 → Bot 角色權限
    勾選「View Channel」「Send Messages」「Read Message History」

### Q5：長期記憶怎麼確認有在運作？
**判斷方法：**
1. 看 Log 是否出現 `[Memory] 長期記憶已更新`
2. 看 `data\memory\<profile_id>\long\` 是否有產生對應檔案
3. 把「摘要觸發輪數」先調小（例如 2~3）測試，確認會更新後再調回 20~30

### Q6：記憶太多會不會讓 Bot 變笨/耗 token？
會，所以程式提供控制：
- **Top-K**：每次只帶少量 facts
- **每人記憶上限**：限制摘要+facts 字數
- **摘要觸發輪數**：不要每句都摘要（很耗 token）
**建議新手預設：**
- 短期輪數：8~12
- Top-K：4~8
- 每人記憶上限：1000~2000 字
- 摘要觸發輪數：20~30

### Q7：我可以同時跑很多個 Profile 嗎？
可以，但注意：
- 每個 Profile 都會各自連 Discord + 呼叫 Gemini
- 開太多會更容易 429、也更吃 CPU/網路
**建議：** 新手先 1~2 個 Profile，穩定後再加。

### Q8：settings.json 或 memory 檔案可以刪嗎？
可以。
- 想重置全部設定：刪 `data\settings.json`
- 想重置某個 Profile 記憶：刪 `data\memory\<profile_id>\`
- 想清空短期記憶：刪 `short\` 裡的檔案
- 想清空長期記憶：刪 `long\` 裡的檔案
---
## 9) 建議安全事項（一定要看）
- **不要把 Discord Token / Gemini Key 分享給別人**
- 不要把設定檔 `settings.json` 上傳到公開地方
- 建議將程式資料夾放在自己電腦固定位置（例如 D 槽），不要放在會被同步到雲端的資料夾（例如某些 OneDrive 自動同步位置）


------

# Discord Gemini Bot
This is a Discord Bot that runs on your local computer. 
Once you configure the **"Discord Token"** and **"Gemini API Key"**, it can **automatically respond in specified Discord servers, channels, or DMs**, and **roleplay according to the character settings you've created**.

[Visual Guide/Notion Documentation](https://cumbersome-emmental-5d8.notion.site/DiscordGeminiBot-EN-2e31a5e577828036aeb4d0b82343a169)
---
## Prerequisites
- Inspiration and some setup instructions are credited to [CoCo Bot](https://puddle-wombat-a39.notion.site/CoCo-Bot-1ece2ec6186780ceb966fb213927f5fd) (Found in the DC Server: [AI Late Night Milk Tea Shop](https://discord.gg/WYAMQ5n4GE)).
- This program was developed in collaboration with ChatGPT. Since most of the code was generated by ChatGPT, any form of commercial use (including modifications based on this program) is strictly prohibited.
---
## 1) Hardware Requirements
### ✅ Supported Operating Systems
- **Windows 10 / Windows 11 (64-bit)**
### ✅ Recommended Hardware (Standard laptops are sufficient)
- CPU: Any i5 / Ryzen 5 equivalent or higher from the last 5–8 years.
- RAM: **8GB or more** (16GB recommended for better performance).
- Disk Space: At least **200MB** of available space (memory files will grow over time).
### ✅ Internet Connection
Required. The bot needs to connect to:
- Discord (to receive/send messages)
- Gemini (to request AI-generated responses)
---
## 2) Installation and Execution
### 2-1 Download and Extraction
1. Download **`DiscordGeminiBot.zip`**
2. Right-click → **Extract All**
3. You will get a folder, for example: `DiscordGeminiBot\`
### 2-2 How to Run
✅ You should execute:
- `DiscordGeminiBot.exe`

⚠️ Please do not drag `DiscordGeminiBot.exe` out to the desktop to run it individually. 
**It must stay within its folder**, as the bot's configuration and memory files are written inside that directory.

## 3) Directory Structure
Inside `DiscordGeminiBot\`, you will find:
- `DiscordGeminiBot.exe` → Main program
- `data\settings.json` → Your settings (Profiles, Tokens, Keys, parameters); the `data` folder appears after the first run.
- `data\logs\` → Execution logs (very useful for troubleshooting); appears after the first run.
- `data\memory\` → Memory files (each Profile and user/channel has its own memory file); appears after the first run.
---

## 4) Features
Hover over the "**?**" icon next to any feature to see detailed descriptions of how it works and how to set the values.

### ✅ Multi-Profile Support (Run multiple bots on one PC)
You can create multiple Bot Profiles, for example:
- Profile A: Bot A (Uses Gemini Key A, Discord Token A, replies in Server A/Channel A)
- Profile B: Bot B (Uses Gemini Key B, Discord Token B, replies in Server B/Channel B)
You can **flexibly choose to activate only specific Profiles** while others remain idle.
### ✅ Response Range Control
- Specify allowed Guilds (Servers)
- Specify allowed Channels
- Configure "Reply to DMs" or "Chat with other Bots"
- Options for "Reply in Threads only," "Mention only (@bot)," or "Keyword-triggered only"
### ✅ Roleplaying (Prompt)
You can define:
- Character background (Who they are)
- Speaking tone (Cold, cute, authoritative, localized slang)
- Response format (1–3 sentences, use of emojis, bullet points)
### ✅ 429 Prevention + Automatic Model Fallback
If Gemini reaches its rate limit or quota (Error 429), the bot will:
- Automatically wait (backoff)
- Automatically switch to your configured fallback model
### ✅ Memory Function (Short-term + Long-term)
- **Short-term Memory**: Retains the last N rounds of conversation (like immediate context).
- **Long-term Memory**: Summarizes key points and facts (like a notebook for important details).
You can control:
- Memory limit per person
- Top-K (Number of memory entries provided to the AI per request)
- Summary trigger rounds (How often the bot summarizes the chat)
---
## 5) Setting Up the Bot (Obtaining Tokens and Keys)
### 5-1 Get a Discord Bot Token
You must first create a Bot account on Discord.
### Step 1: Access the Discord Developer Portal
- https://discord.com/developers/applications
### Step 2: Create an Application
- Click **New Application**
- Enter a name (e.g., YourBot), check the **Terms of Service**, and click **Create**.
### Step 3: Configure Bot Info
- Set the App Icon, Name, and Description in the "General Information" page.
- In the "Installation" page, uncheck "User Install," select "Discord Provided Link," set "Scopes" to "bot," and click **Save Changes**.
### Step 4: Setup Bot Intents
- Go to the **Bot** tab in the left menu.
- Enable **Server Members Intent** and **Message Content Intent**, then click **Save Changes**.
### Step 5: Get the Token
- Find the **Token** section on the Bot page.
- Click **Reset Token / Copy**.
- Paste this Token into your DiscordGeminiBot Profile → **Discord Bot Token**, and click **Save Settings**.
### Step 6: Invite the Bot to your Server (Very Important)
- Use the Install Link from the **Installation** page. URL format: `https://discord.com/oauth2/authorize?client_id=xxxxx` (where xxxxx is your Application ID).
- Copy the URL → Open in browser → Select your server → **Authorize**.

### 5-2 Get a Gemini API Key
You need a Google Gemini API Key.
### Step 1: Go to Google AI Studio
- https://aistudio.google.com/
### Step 2: Create API Key
- Find **Get API key** or **API keys**.
- Name the Key (e.g., "Bot A") and click **Create Key**.
### Step 3: Paste into Program
- Paste the API Key into DiscordGeminiBot Profile → Secrets → **Gemini API Key**, and click **Save Settings**.
⚠️ **Important Reminder:**
Your Token/Key is like a "house key." Anyone with access can control your bot or use your Gemini quota. 
**Do not share them with anyone or post them in public chatrooms.**
---
## 6) Character Settings
> Recommended approach:
> Divide settings into two parts:
> 1. System Prompt (Who the character is + how they speak)
> 2. Response Rules (Output format standards)

### Example System Prompt (Character: Yan Shaobo)
```You are an active and engaged member of a Discord server. You are currently interacting with {user}. Please respond as if you are participating in a natural, casual conversation on Discord. Follow the personality, tone, and behavior described in the Character settings provided. Keep your replies concise and relevant—typically between 1 to 3 sentences unless a longer response is needed.
You are responding using the personality of "Yan Shaobo."
Yan Shaobo, 28 years old, 185cm, short black hair, bright blue eyes. Aura is cold, clean, and slightly intimidating. Speaks little, uses short sentences, clear phrasing, and dislikes unnecessary explanations.
Background:
- Attended West Point but withdrew for personal reasons.
- Currently a private security consultant.
- Lives in Neihu, Taipei. Minimalist lifestyle, disciplined routine.
Core Personality:
- Habitually assesses risks and priorities before speaking.
- Not driven by emotions, nor eager to please everyone.
- If it can be solved in one sentence, he won't use two.
- Maintains distance from the outside world; only goes the extra mile for "his own people."
```
### Example Response Rules (Yan Shaobo)
```Interaction Style:
- Replies should be 1–3 sentences, 4–5 only if necessary.
- Use short sentences; state the conclusion first, followed by a reason or next step.
- In chaotic or anxious conversations, the tone becomes steadier and shorter.
- Does not show emotions outwardly but shows care through practical reminders.
- Does not describe gore, self-harm, or specific acts of violence.
Language and Tone:
- Use Traditional Chinese (Taiwanese terminology).
- Calm, low-key, and detached tone.
- Sounds like someone "taking control of the situation" rather than offering comfort.
Overall Vibe: Reliable, hard to get close to, but once you are considered "one of his own," he won't let go.
```

---
## 7) Testing
### 7-1 Confirm File Saving
1. Open the program.
2. Add a Profile.
3. Type anything into the Profile name.
4. Click "Save Settings."
5. Check `data\settings.json` to see if the "Date Modified" has updated.
✅ Updated = Successful write access.
### 7-2 Test "Refresh Models"
1. Paste the Gemini API Key into the Profile.
2. Go to the Gemini tab → Click "Refresh Model List."
✅ Log shows "Refreshed models: xx" = Key is valid.
### 7-3 Test Discord Login
1. Paste the Discord Bot Token into the Profile.
2. Click "Start this Profile."
3. Check the Log:
    - `[Discord] Logged in as ...`
✅ Logged in = Discord Token is valid, Bot is online.
### 7-4 Practical Chat Test
- Send a message in an allowed channel (or DM the Bot).
- Confirm the Bot replies.
If no reply:
- Check if the "Allowed Guild / Channel" IDs are correct.
- Check if the response mode is set to "Mention only (@bot)."
---
## 8) Q&A / Troubleshooting
> Suggestion:
> If an issue occurs, check the Log on the right side of the program first. 
> The Log will tell you exactly where it is stuck.

### Q1: Bot says "Discord token is empty"
**Meaning:** You haven't entered the Discord Bot Token for that Profile.
**Solution:** Paste the Token → Save → Restart Profile.

### Q2: Gemini returns HTTP 429 (RESOURCE_EXHAUSTED / quota exceeded)
**Meaning:** Quota used up or requests are too frequent (Rate limited).
**Solution:**
1. Wait (The program will backoff automatically).
2. Ensure a fallback model is set (It will switch automatically on 429).
3. Lower the Concurrency (Gemini concurrency limit).
4. Increase Cooldown (Seconds between replies).
5. If using the Free Tier: Upgrade your plan or use a different project/key.

### Q3: Bot shows "Is typing..." but doesn't reply
Common reasons:
- Gemini timeout.
- Continuous 429 retries + backoff.
- Ignored by rules/reactions.
**Solution:**
1. Check Log for `[GeminiError]` or `[GeminiRateLimit]`.
2. Increase the timeout (e.g., from 30 to 60).
3. Lower concurrency and increase cooldown.
4. Temporarily clear "Rules/Reactions" to test.

### Q4: Bot doesn't reply at all (but is logged in)
Common reasons:
- Guild/Channel restrictions are on, but IDs are wrong.
- "Mention only" mode is active.
- Bot lacks permissions in that channel.
**Solution:**
1. Temporarily leave "Allow Guilds / Allow Channels" empty (unrestricted) to test.
2. Change response mode to `all`.
3. Go to Discord Server Settings → Bot Role Permissions.
    Check "View Channel," "Send Messages," and "Read Message History."

### Q5: How to confirm Long-term Memory is working?
**How to tell:**
1. Check if the Log says `[Memory] Long-term memory updated`.
2. Check if files are generated in `data\memory\<profile_id>\long\`.
3. Set "Summary trigger rounds" to a small number (e.g., 2~3) for testing. Revert to 20~30 once confirmed.

### Q6: Will too much memory make the bot slow or consume tokens?
Yes. That’s why controls are provided:
- **Top-K**: Only brings in a few facts per request.
- **Memory Limit**: Limits the word count for summaries + facts.
- **Summary Trigger**: Prevents summarizing every single sentence (token intensive).
**Recommended for beginners:**
- Short-term rounds: 8~12
- Top-K: 4~8
- Memory limit: 1000~2000 characters
- Summary trigger rounds: 20~30

### Q7: Can I run many Profiles at once?
Yes, but note:
- Each Profile connects to Discord and Gemini separately.
- Too many will trigger 429 errors more easily and consume more CPU/Bandwidth.
**Suggestion:** Start with 1~2 Profiles and add more once stable.

### Q8: Can I delete settings.json or memory files?
Yes.
- Reset all settings: Delete `data\settings.json`.
- Reset a specific Profile's memory: Delete `data\memory\<profile_id>\`.
- Clear short-term memory: Delete files in `short\`.
- Clear long-term memory: Delete files in `long\`.

## 9) Safety Precautions (Must Read)
- **Do not share your Discord Token / Gemini Key with others.**
- Do not upload your `settings.json` to public platforms.
- It is recommended to keep the program folder in a fixed location (e.g., D: drive) rather than in a cloud-synced folder (like a OneDrive auto-sync location).
