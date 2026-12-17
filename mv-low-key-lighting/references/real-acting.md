# 真人表演感（v2 新增，兩種光影模式共用）

AI MV 最假的地方通常不是光，是人：身體靜止、直視鏡頭、只有嘴在動。真人 MV 的演員大多數時間不看鏡頭，他們在做事、在看某個人、在想事情。把下面六件事寫進提示詞，畫面立刻像真人演的。

## 六個關鍵

### 1. 眼神有對象
不要 `looking at camera`，要寫在看什麼：
`eyes looking at someone specific off-camera`、`glancing at the mirror`、`looking down at her hands`、`watching the rain outside the window`
直視鏡頭只留給副歌最有力的一兩秒，用多了就像 AI 人。

### 2. 手有事做
手沒事做是 AI 感第一名。給手一個真實任務：
`hands busy with a real task` 再加具體動作：捏裙角、握書包帶、摸櫃門、用膠帶黏東西、摺紙、轉杯子、撥頭髮。

### 3. 微表情是連續的
不要寫 `sad expression`，寫變化過程：
`a smile fading slowly`、`lips parting then closing`、`eyes moving first, head following a beat later`、`blinking slowly, holding back tears without crying`
情緒越收斂，越像真人。哭到崩潰是廣告，忍住不哭是電影。

### 4. 身體有重量與慣性
`weight shifting from one foot to the other`、`shoulders rising with a slow breath`、`hair strands moving imperfectly in the wind`、`clothes settling after movement`
AI 人常常像漂浮的雕像，呼吸和重心能把人拉回地面。

### 5. 背景是活的
主角不是唯一會動的東西：
`background people living their own moment, chatting and walking, slightly out of focus`
同學聊天、路人經過、貓走過畫面，世界活了，主角就真了。

### 6. 特寫不只給臉
手、腳、耳朵、嘴唇、後頸的特寫，是攝影師在場的證據：
`extreme close-up of hands`、`close-up of feet shifting nervously`、`profile close-up, eyelashes catching window light`
一支 MV 至少安排兩個非臉部特寫。

## 共用提示詞句（直接接在光影提示詞後面）

```
naturalistic acting, not posing for camera, eyes looking at something specific off-camera, subtle micro-expressions, lips parting then closing, hands busy with a real task, slight head movement after the eyes move, imperfect hair strands, background people living their own moment, documentary realism, shot on 35mm film, subtle grain
```

負面詞：
```
no posing, no staring into camera, no frozen body with only mouth moving, no plastic skin, no beauty filter, no symmetrical perfect face
```

## 表演檢查清單

- [ ] 主角的眼神有明確對象，不是盯著鏡頭
- [ ] 手在做一件具體的事
- [ ] 表情有變化過程，不是定格情緒
- [ ] 有呼吸、重心、髮絲這類身體細節
- [ ] 背景有人或物在自己動
- [ ] 有至少一個手／腳／側臉特寫
- [ ] 嘴巴動的時候有聽眾或理由，不然嘴閉著
