# 《傷寒考》（山田圖南，安永八年序，千葉大學附屬圖書館亥鼻分館，國書 300055275） / Shōkan kō — Yamada Tonan’s Reading of the Treatise on Cold Damage (Prefaces dated 1779)

山田圖南的《傷寒考》討論如何讀張仲景的《傷寒論》。千葉大學藏本的兩篇序署安永己亥（1779）。他援引古書和前人的注解，逐條辨析文義，並討論篇章的次序。書中有眉注、正文、附錄〈新訂序論〉與青藜閣書目，可用來研究江戶時代醫家的讀書方法、漢文訓讀及醫書流通。

一冊 53 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

In Shōkan kō, Yamada Tonan examines how to read Zhang Zhongjing’s Treatise on Cold Damage (Shanghan lun). His discussions of wording and arrangement draw on early texts and commentaries. The Chiba University copy includes two prefaces dated 1779, marginal notes, a revised preface in the appendix and a bookseller’s catalogue. These materials document the study and circulation of Chinese medical classics in Edo Japan.

All 53 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300055275-shokanko/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055275) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055275/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055275-shokanko)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 004 幅扉頁與序，007 左起正文，042 右為圖南先生嗣出書目、左起附錄，044 左起青藜閣書目。上下分段的書目先上段再下段，段內從右至左。
- 051 和 052 為同一開重攝，052 翻起書角。逐欄本保留兩幅，閱讀本略去 052。

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕標小字與訓點，以｜隔雙行。閱讀本保留可辨的句讀及夾注，省去旁訓，不補現代標點。 共 804 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The main text starts at 007 L, the appendix at 042 L and the publisher’s list at 044 L. Only the reading text and PDF omit the second photograph at 052.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 4953 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 93 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 91 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](https://github.com/poplolioi11/chiba-300055275-shokanko/blob/v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄本標示小字、旁訓和可辨句讀。另錄附錄、雙行小注與書坊目錄。書眉和印記另見幅註。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column text marks small print, glosses and visible punctuation. The appendix, interlinear notes and the appended catalogue are transcribed. Frame notes describe marginalia and seals.</p>

## Notes

<p>千葉大學藏 80278。館目著錄安永八年，兩序署年相合，印次未定。扉頁題「圖南先生著」，卷首署「山田正珍」。第 051、052 幅為同一開重攝，逐欄本保留兩幅，閱讀本略去第 052 幅。館方影像不隨附，僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, 80278. Source DOI 10.20730/300055275. The title leaf and opening of the text use different forms of the author’s name. The reading text omits the repeated photograph at frame 052. No source scans are distributed. For historical research.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《傷寒考》（山田圖南，安永八年序，千葉大學附屬圖書館亥鼻分館，國書 300055275） / Shōkan kō — Yamada Tonan’s Reading of the Treatise on Cold Damage (Prefaces dated 1779)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300055275-shokanko/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055275-shokanko/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
