<p align="center"><img src="docs/images/icon.png" width="160" alt="AI Town Plus"></p>

<h1 align="center">AI Town Plus</h1>

一個由 AI 居民組成、會自己生活的像素小鎮。
居民由你選的 AI 扮演，會自己生活、聊天、聊八卦；小鎮有自己的時間、日夜和天氣。一開始選一個自己的樣子，從家門口出發，把小鎮和家佈置成你喜歡的樣子。內建音樂和音效，也都可以換成你自己的。

**[完整使用手冊](docs/使用手冊.md)**　·　[English](#english)

<p align="center"><img src="docs/images/town.webp" width="860" alt="居民在小鎮裡散步、聊天"></p>

## 看看小鎮

| | |
| --- | --- |
| <img src="docs/images/ai-services.webp" alt="AI 服務列表"><br>**一次接好幾種 AI**<br>Claude、Gemini、OpenAI、Groq、DeepSeek，或在自己電腦跑的 Ollama、LM Studio，綠燈就是接好了。 | <img src="docs/images/ai-assign.webp" alt="居民分配 AI"><br>**每位居民用不同的 AI**<br>讓不同 AI 住在同一個小鎮，看看誰比較健談。也能設定誰會主動找人聊天。 |
| <img src="docs/images/chat.webp" alt="跟居民聊天"><br>**走過去就能聊天**<br>每位居民記得你們聊過什麼，還會跟你分享鎮上的八卦。 | <img src="docs/images/feed.webp" alt="小鎮動態"><br>**居民之間也會自己聊**<br>「小鎮動態」記下居民之間的每段對話，可以按天數翻看。 |
| <img src="docs/images/persona.webp" alt="居民個性設定"><br>**幫居民寫個性**<br>職業、背景、說話風格、口頭禪都能改。只想到一句話？按「AI 幫我寫」。 | <img src="docs/images/import.webp" alt="匯入角色"><br>**匯入自己畫的角色**<br>丟一張像素角色圖，馬上預覽走路動畫，取好名字和個性就搬進小鎮。 |
| <img src="docs/images/decor.webp" alt="佈置模式"><br>**佈置小鎮和自己的家**<br>按 B 進佈置模式，房子、樹、農田、動物，拖到哪裡就放哪裡。 | <img src="docs/images/look.webp" alt="選擇你的樣子"><br>**選一個自己的樣子**<br>第一次進來挑一個，之後點自己的頭像或家裡的鏡子隨時換。 |

> 截圖裡的對話是示範用的，實際內容由你接上的 AI 依照每位居民的個性即時產生。

## 下載

到右邊的 **[Releases](https://github.com/SiaoXiao/ai-town-plus-releases/releases/latest)** 下載最新版：

| 系統 | 檔案 |
| --- | --- |
| Mac（Apple 晶片，M1 以後） | `AI.Town.Plus-版本-arm64.dmg` |
| Mac（Intel） | `AI.Town.Plus-版本.dmg`（檔名沒有 arm64） |
| Windows 10 / 11 | `AI.Town.Plus.Setup.版本.exe` |

### Mac 第一次打開

App 目前沒有 Apple 開發者簽章，第一次打開時 macOS 會擋下來：

1. 把 AI Town Plus 拖到「應用程式」資料夾
2. 打開一次，看到「無法打開」時按「完成」
3. 到「系統設定 → 隱私權與安全性」，往下找到 AI Town Plus，按「強制打開」

之後就能正常打開。

> 如果看到「已損毀，無法打開」，代表你下載的是舊的 1.0.0，請改下載最新版。

### Windows 第一次打開

如果出現「Windows 已保護您的電腦」，按「其他資訊 → 仍要執行」。

## 讓居民開口說話

居民要接上一個 AI 才會聊天，沒接的話他們只會散步。到 App 的「設定 → AI 與居民 → 新增 AI」：

- **Google Gemini**、**Groq**：有免費額度，到官網申請 API 金鑰貼上即可
- **Ollama**、**LM Studio**：在自己電腦上跑，完全免費、不用金鑰
- Claude、OpenAI、DeepSeek、OpenRouter 也都支援

按「測試連線」，看到綠燈就能聊天。金鑰只會加密存在你自己的電腦裡。

## 回報問題、提建議

到 **[Issues](https://github.com/SiaoXiao/ai-town-plus-releases/issues/new/choose)** 選「回報問題」或「功能建議」，照表單填寫。
App 裡告示牌或「設定 → 資料」的「回報問題」也會帶你到這裡，並自動填好版本和系統。

## 你的資料放在哪

| 系統 | 位置 |
| --- | --- |
| Mac | `~/Library/Application Support/AI Town Plus` |
| Windows | `%APPDATA%\AI Town Plus` |

想清乾淨：App 裡「設定 → 資料 → 刪除所有資料」。

關掉視窗或按「設定 → 離開遊戲」，遊戲會完全關閉，不會在背景執行。公佈欄的提醒只在遊戲開著時會響，重要的事請加到電腦的行事曆。

---

## English

<p align="center"><img src="docs/images/town.webp" width="860" alt="Residents walking and chatting in town"></p>

A pixel-art town of AI residents who live their own lives. Each resident is played by an AI you choose: they wander, chat and gossip, while the town has its own clock, day and night, and weather. You pick your own look, start at your front door and decorate the town and your home. Music and sound effects are built in, and can be swapped for your own.

**What you can do:** connect several AI services at once (Claude, Gemini, OpenAI, Groq, DeepSeek, or local Ollama and LM Studio) and give each resident a different one; walk up and chat with residents, who remember you and share town gossip; read every conversation residents have with each other in the town feed; write each resident's personality, or let AI draft it from one line; import your own pixel character; decorate the town and your home. Screenshots are above (interface in Traditional Chinese; English and Japanese are built in).

**Download:** get the latest installer from **[Releases](https://github.com/SiaoXiao/ai-town-plus-releases/releases/latest)**: `…-arm64.dmg` for Apple silicon Macs, the other `.dmg` for Intel Macs, `Setup ….exe` for Windows 10/11.

**Mac first launch:** the app isn't signed yet. Open it once, then go to System Settings → Privacy & Security and click "Open Anyway".
A full manual (Traditional Chinese) is in [docs/使用手冊.md](docs/使用手冊.md).
If macOS says the app is "damaged", you have the old 1.0.0: download the latest version instead.
**Windows first launch:** if SmartScreen appears, click "More info → Run anyway".

**Make residents talk:** Settings → AI & Residents → ＋ Add AI. Gemini and Groq have free tiers; Ollama and LM Studio run locally for free. Keys are stored encrypted on your own computer only.

**Report a bug / suggest an idea:** open an **[Issue](https://github.com/SiaoXiao/ai-town-plus-releases/issues/new/choose)**.
