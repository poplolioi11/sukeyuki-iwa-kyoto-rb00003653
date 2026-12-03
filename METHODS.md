# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、33 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。保留漢字與正文大小的片假名、原欄序、少量旁添字和墨色圈點。部分書口及紙頂蟲道壓過字筆，依實見標缺、留候選，印文與正文字錨各自記錄。

本機古籍 OCR 在 32 幅提供文字候選；第 33 幅封底直接回圖。薄墨、蟲損、印記疊字及欄序以原圖逐幅核對。逐幅評估正面墨書、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 33 canvases were inspected against the source images with AI assistance. Local historical OCR supplied candidates for 32 canvases. Frame 33, the back cover, was reviewed directly. The images were checked for thin ink, damaged columns, overlapping seals and column order.The transcription preserves vertical columns, full-size katakana, original ink circles and separately anchored insertions. Worm damage crossing individual characters is marked where it affects the text. Seals and writing on the manuscript faces remain distinct. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003653) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00003653/manifest.json)
