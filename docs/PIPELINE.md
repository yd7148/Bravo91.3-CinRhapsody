# 資料流程（Pipeline）

本 repo 由「星夜狂想曲」節目音檔、ASR 逐字稿與 BRAVO FM91.3 官方曲目資料自動整理而成。
以下流程可每週或每月重複執行。

## 流程總覽

```mermaid
flowchart TD
    A[BRAVO FM91.3 官方節目頁<br/>choice/program_detail] -->|抓取 MP3| B[mp3/ 音檔]
    B -->|Qwen3-ASR + AST| C[transcripts/ 逐字稿與 SRT]
    B -->|ffmpeg 合併封面| D[video/batch/ MP4]
    A -->|program_detail_song| E[官方曲目清單<br/>藝人/專輯/曲名]
    C --> F[整併每集資料<br/>episode_data/date.json]
    E --> F
    F --> G[產生說明與標題<br/>upload_plan.json]
    F --> H[產生 GitHub 資料夾<br/>episodes/date-theme/]
    G --> I[YouTube 批次上傳<br/>標題/說明/播放清單]
    I --> J[youtube_uploads.json<br/>影片連結]
    J --> H
    H --> K[git push<br/>Bravo91.3-CinRhapsody]
```

## 每集資料夾內容

| 檔案 | 說明 |
|---|---|
| `README.md` | 該集摘要、官方來源、YouTube 連結、曲目表 |
| `metadata.json` | 結構化資料（曲目、段落、來源、連結） |
| `transcript.md` | Qwen3-ASR 逐字稿（主持人＋音樂段落） |
| `subtitles-host.srt` | 主持人字幕 |
| `subtitles-full.srt` | 完整字幕 |
| `lyrics.md` | 官方曲目 + 節目中的歌詞段落（ASR） |
| `asr/transcription-info.json` | 語音辨識模型與音訊資訊 |

## 排序原則

- 本表與索引皆以**日期由新到舊**呈現。
- YouTube 播放清單的「預設影片順序」設為**發布日期（最新）**；因此每隔一段時間上傳新集數後，最新一集會自動排在最前面，不需要手動搬移。

## 重複執行（每週／每月）

1. 從 BRAVO FM91.3 下載新集數 MP3。
2. 跑 ASR（Qwen3-ASR）產生逐字稿與字幕。
3. 抓官方曲目頁（`choice_program_detail_song`）。
4. 執行整併與說明產生。
5. 上傳 YouTube，加入播放清單。
6. 把新的影片連結寫回 `metadata.json` 與根目錄索引，`git push`。

> 歌詞為 ASR 自動辨識結果，可能有錯字；曲目以官方節目頁為準。
