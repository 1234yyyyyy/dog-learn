# 狗狗學習 🐶

四個用圖片玩的學習小遊戲，目標是讓使用者邊玩邊熟悉學習資料。

🎮 **線上遊玩：** https://1234yyyyyy.github.io/dog-learn/

| 版本 | 檔案 | 玩法 |
|---|---|---|
| 🏃 跑酷版 | [`runner.html`](https://1234yyyyyy.github.io/dog-learn/runner.html) | 題目出現後有兩個答案，狗狗跳到哪一條跑道就選哪一個；答對加速，答錯減速 |
| 🍳 料理版 | [`cooking.html`](https://1234yyyyyy.github.io/dog-learn/cooking.html) | 看目標菜色，從候選食材挑出正確的放進鍋裡；全部放對就「登登！」完成一道菜 |
| 🔍 柴柴怎麼了 | [`emotion.html`](https://1234yyyyyy.github.io/dog-learn/emotion.html) | 「為什麼？」題：看柴柴的表情、點場景裡的線索，從 3 張圖選出原因；「接下來呢？」題：看情境，從 3 張圖猜下一步。答對播「登登！」和結果畫面 |
| 👗 柴柴變裝秀 | [`dressup.html`](https://1234yyyyyy.github.io/dog-learn/dressup.html) | 看目標人物圖卡，從 10 張道具卡把對的帽子、衣服、道具拖到（或點）柴柴身上，每穿對一件跳出一句「為什麼適合」的小知識；全部穿好有特別動作（例如打開電風扇吹起夢露的裙子），再走秀「登登！」。另有自由模式，可隨意搭配、拍照存成 PNG |

- 每個遊戲都是單一 HTML 檔，圖片已內嵌在檔案裡，不需要另外的資料夾。
- 入口頁 `index.html` 有四張大卡片，點了進入對應的遊戲。
- 透過 GitHub Pages（`main` 分支根目錄）發佈。
- `emotion.html` 的題庫（`BANKS`）格式寫在檔案裡的註解，可以換成任何科目的「原因→結果」題（社交情緒、自然科學因果、安全教育…）。
- `dressup.html` 的道具（`ITEMS`）和題庫（`BANKS`，每個主題有 `items`、`facts`、`finale`）格式寫在檔案裡的註解，可以換成職業、歷史人物、各國服飾、科學裝備等任何「穿戴＋知識」的主題。
