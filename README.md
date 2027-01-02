# Upstream 溯源

42 章的英文短篇小說，用一個完整的故事涵蓋 5,375 個 TOEIC 與 TOEFL 單字，附繁體中文譯文與朗讀。

**線上閱讀：<https://weiwei84530.github.io/story-upstream/>**

- 英文、中英對照、中文三種讀法
- 游標停在單字上，顯示音標、詞性與中文意思；每章末有單字表
- 固定在頁面底部的朗讀播放器：播完停止、播下一章或重複本章

| 路徑 | 內容 |
|---|---|
| `index.html`、`chapters.json`、`gloss.json` | 閱讀頁與資料 |
| `chapters/` | 英文正文 |
| `translation/` | 繁體中文譯文 |
| `audio/` | 朗讀音檔（陸續補上） |

## 來源與授權

- 朗讀由 [elevenlabs.io](https://elevenlabs.io) 生成，僅供非商業使用。
- 單字選自 [RealKai42/qwerty-learner](https://github.com/RealKai42/qwerty-learner)（TOEIC，GPL-3.0）與 [mahavivo/english-wordlists](https://github.com/mahavivo/english-wordlists)（TOEFL），經合併、去重並重新整理解釋。
- 除上述第三方來源外，© 2026–2027 weiwei84530，保留所有權利。
