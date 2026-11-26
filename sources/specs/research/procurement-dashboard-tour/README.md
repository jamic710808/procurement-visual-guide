# 從支出總覽到逐單追蹤

- 觀看入口是 out/watch.html，可跳至 10 頁及開頭、結尾。
- 成品為 out/procurement-dashboard-tour.mp4，另附 out/captions.vtt。
- huashu-motion 可編輯構圖在 index.html、tour.js、timeline-data.js。建議以 om studio 開啟整個製作資料夾。
- 頁序與旁白原文見 scenes.json。聲音來源見 voice-ledger.json，配樂來源見 MUSIC-LICENSE.md。
- 重建影片可執行 tools/render.ps1。要重排字幕與重新混音，先執行 python -X utf8 tools/mix.py。
- 音畫對齊使用本機語音辨識；若要重跑，需要 faster-whisper、相同的本機模型快取、FFmpeg 和 Python。
- 本機 Microsoft JhengHei 用於渲染。第 02 頁的游標標示操作位置，第 06 頁另有實際年份篩選的存檔畫面。
- 驗證：om check 0 錯誤，Chrome 放映頁 12 章節跳轉、MP4 全片解碼、十頁成品畫面抽查均完成。om qa 未見單格跳閃，開場與閱讀停留採較低動態。
驗收後已清理分段配音及未混音暫存。現有混音 assets/mix.wav 可供重新渲染。若要重做配音，依序執行 tools/voice.py、tools/align.py、tools/mix.py。
