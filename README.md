# MV 低調光影 Skill

> 形容詞是願望，攝影指令才是控制。

這是傑森老師（Jason Tsao／BoomBro炮炮哥）送給學生的小禮物：一套把 MV 氛圍翻譯成 AI 工具聽得懂的打光指令的方法。

很多人用 AI 做 MV，畫面總是太亮、太均勻、太塑膠，夜晚拍得像開著大燈的房間。問題通常不在工具，而在提示詞只寫了「電影感、唯美、憂鬱」這種形容詞。這個 Skill 教你的 AI 助手改用燈光師的語言：光源幾個、從哪來、畫面多少比例是黑的、臉受光多少、只用哪兩種顏色、不要什麼。

## 裡面有什麼

- `mv-low-key-lighting/SKILL.md`：Skill 本體，Claude／Muse 等支援 Agent Skills 的工具直接安裝
- `mv-low-key-lighting/references/prompt-recipes.md`：七組可直接複製的場景提示詞（錄音室、公寓、雨夜街頭、小吃店、車內、舞台、窗邊光）
- `chatgpt/gpt-instructions.md`：ChatGPT 用，貼進 Custom GPT 或專案指令
- `universal-prompt.md`：任何 AI 對話都能用，整段貼上就能開始
- `examples/example-requests.md`：安裝後可以這樣問的範例

## 怎麼安裝

### Claude（claude.ai／桌面版）

1. 下載本專案的 `mv-low-key-lighting.zip`（或自己把 `mv-low-key-lighting` 資料夾壓縮成 zip，注意 zip 裡最外層要是這個資料夾本身）
2. 到 Claude 的 **Customize → Skills**，點 **+ → Create skill → Upload a skill**，選 zip 上傳
3. 把這個 Skill 的開關打開。之後你聊到 MV、打光、畫面太亮，Claude 會自動套用

### Claude Code

把 `mv-low-key-lighting` 資料夾放進 `~/.claude/skills/`（個人用）或專案的 `.claude/skills/`（團隊共用）即可。

### Muse 與其他支援 Agent Skills 的工具

把 `mv-low-key-lighting` 資料夾放進該工具的 skills 目錄，或依該工具的 Skill 安裝方式匯入。SKILL.md 是開放格式，不綁單一平台。

### ChatGPT

ChatGPT 不能直接安裝 SKILL.md，但有兩條路，效果一樣：

1. **最簡單**：打開 `universal-prompt.md`，整段複製貼到新對話的第一則訊息，接著說你的需求
2. **長期用**：建立 Custom GPT（或專案），把 `chatgpt/gpt-instructions.md` 的內容貼進 Instructions 欄位；之後每次打開就能用

### 其他 AI（Gemini、Grok 等）

一樣用 `universal-prompt.md`，整段貼上即可。

## 安裝後可以這樣問

- 「我要做一支抒情歌 MV，女主角一個人在公寓等訊息，9:16，幫我寫逐鏡頭提示詞」
- 「我生成的夜晚畫面為什麼看起來像白天？這是我的提示詞，幫我改」
- 「給我雨夜街頭的打光提示詞，台語歌用的，人物小一點」
- 「這張圖太塑膠了，怎麼調提示詞讓皮膚真實一點」

## 核心原則（先記這五句）

1. 只有一個主光，方向寫清楚
2. 畫面多少比例是黑的，直接寫數字
3. 臉半邊受光，不要整張打勻
4. 顏色只用兩種：一個冷色底、一個暖色點綴
5. 明確寫不要什麼：no fill light、no beauty lighting

## 授權

CC BY 4.0：可以自由使用、改作、分享，包含商業用途，請保留作者標示（傑森老師 Jason Tsao）。

## 作者

傑森老師 Jason Tsao（BoomBro炮炮哥），AI 影音顧問／講師，敏實科技大學 AI 多媒體與短影音製作授課教師。
