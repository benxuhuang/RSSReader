

請建立一個**純前端的 RSS 閱讀器網頁**，用於解析並顯示指定 RSS（XML）內容，具體需求如下：

### 一、技術與部署限制

* **僅使用 HTML、CSS、JavaScript（Vanilla JS）**
* 所有程式碼必須放在 **單一 HTML 檔案**
* 不可使用任何後端技術或外部 Server
* 可直接部署於 **GitHub Pages**
* 不依賴前端框架（如 React、Vue）

### 二、RSS 載入與資料處理

* 提供一個輸入欄位讓使用者輸入 **RSS URL**
* 點擊「載入」後：
    * 使用 `fetch` 取得 RSS XML
    * 解析 XML（支援 `content:encoded` 與 `dc:creator`）
* 成功載入後：
    * 將 RSS URL 儲存於 `localStorage`
    * 下次開啟頁面時，自動讀取並載入該 RSS
* 需處理常見錯誤狀況（例如：CORS、無法取得內容、XML 格式錯誤），並顯示簡易錯誤提示

### 三、畫面呈現需求

* 整體風格為 **黑色主題（Dark Mode）**
* 版面簡潔、閱讀導向
* 支援 **響應式設計**
    * 桌面：寬版閱讀
    * 行動裝置：單欄排列、易於滑動
* 每個 RSS 項目需清楚顯示以下欄位：
    * 標題（可點擊，於新分頁開啟）
    * 發布日期（格式化顯示）
    * 作者
    * 來源（`source`）
    * 內容摘要（由 `content:encoded` 擷取，避免顯示過長）
* 各 RSS 項目之間需有明顯的視覺分隔線

### 四、分頁功能

* 支援 **前端分頁**
* 每頁顯示 **10 筆 RSS 項目**
* 提供：
    * 「上一頁」
    * 「下一頁」
* 顯示目前頁碼與總頁數
* 分頁切換時不重新抓取 RSS，只操作已解析的資料

### 五、程式碼品質要求

* JavaScript 結構清楚，適度模組化（即使在單一檔案中）
* CSS 使用變數（CSS Variables）管理主題色
* HTML 語意化標籤（`header`, `main`, `article`, `nav` 等）
* 程式碼需附上必要註解，方便日後維護

### 六、測試用 RSS URL

請以以下 RSS 作為範例進行開發與示範：

```
https://www.rssrssrssrss.com/api/merge?feeds=NoIgFgLhAOBcD08DOECuATAnmA9igdAEYA2OA5ktDhPgMY4C28AZgKavpLxUpfqvMAhqmIQQAGnBQ4iNhyT456QqgBOAO1aq6jeABFBqgNYQwq1oPQSpMBPDCpB6gLTEAluqKkKVGvSZKXDwQfALCotaQtrLsnIqxKhpaOkxuuADuWpHSdoHxHIma2v7wACpgrADqbsTE1bWVrITZMEh29MSoDOoKtGButEasLrioSKz4mhAssfgAHgzELdBtMfL5ympFKfAA0h5kRjjqZABCqqi0rMur8CTk+EaCxE74-ABu8KpICgtLklEVnZ7mR8A53PgIOl4IIIIxnH15osbnYIAAvJxkBgKJCoQgoQSDHZKEAAXSAA
```

---

## 🔍 我幫你「偷偷補強」的關鍵點（你原本沒明講，但很重要）

1. **明確禁止前端框架**  
    → 避免模型用 React/Vue，確保 GitHub Pages 零設定可跑。
2. **XML 命名空間支援**
    * `content:encoded`
    * `dc:creator`  
        很多實作會漏，這是 RSS 解析最常出 bug 的地方。
3. **CORS 與錯誤處理**  
    → 現實中 RSS 90% 會遇到，模型若沒被要求通常直接忽略。
4. **分頁「不重新 fetch」**  
    → 避免效能差、也比較符合實際產品設計。
5. **語意化 HTML + CSS Variables**  
    → 讓產出不只是 demo，而是「可維護的小工具」。


XML內容範例:
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:content="http://purl.org/rss/1.0/modules/content/" xmlns:dc="http://purl.org/dc/elements/1.1/">
  <channel>
    <title>Merged Feed</title>
    <description>Combined feed from .NET Walker, 黑暗執行緒, Huan-Lin 學習筆記, ihower { blogging }, The Will Will Web, 安德魯的部落格, KingKong Bruce記事, 愷開的部落格, Huli&apos;s blog, 小海報</description>
    <link>https://www.rssrssrssrss.com/api/merge?feeds=NoIgFgLhAOBcD08DOECuATAnmA9igdAEYA2OA5ktDhPgMY4C28AZgKavpLxUpfqvMAhqmIQQAGnBQ4iNhyT456QqgBOAO1aq6jeABFBqgNYQwq1oPQSpMBPDCpB6gLTEAluqKkKVGvSZKXDwQfALCotaQtrLsnIqxKhpaOkxuuADuWpHSdoHxHIma2v7wACpgrADqbsTE1bWVrITZMEh29MSoDOoKtGButEasLrioSKz4mhAssfgAHgzELdBtMfL5ympFKfAA0h5kRjjqZABCqqi0rMur8CTk+EaCxE74-ABu8KpICgtLklEVnZ7mR8A53PgIOl4IIIIxnH15osbnYIAAvJxkBgKJCoQgoQSDHZKEAAXSAA</link>
    <lastBuildDate>Wed, 31 Dec 2025 07:55:49 GMT</lastBuildDate>
    <generator>rssrssrssrss</generator>
    <item>
      <title>Agentic Search: 搜尋技術不會消失，只是變成 Agent 工具</title>
      <link>https://ihower.tw/blog/13595-agentic-search</link>
      <guid>https://ihower.tw/blog/?p=13595</guid>
      <pubDate>Wed, 31 Dec 2025 06:22:03 +0000</pubDate>
      <dc:creator><![CDATA[ihower]]></dc:creator>
      <content:encoded><![CDATA[看了兩場關於 Agentic Search 的演講，分別來自 AWS OpenSearch 的 John Ha &#8230; <p class="link-more"><a href="https://ihower.tw/blog/13595-agentic-search" class="more-link">閱讀全文<span class="screen-reader-text">〈Agentic Search: 搜尋技術不會消失，只是變成 Agent 工具〉</span></a></p>]]></content:encoded>
      <category>LLM</category>
      <source url="http://feeds.feedburner.com/ihower">ihower { blogging }</source>
    </item>
    <item>
      <title>【笨問題】Linux 查程序 CPU 使用率 - ps 與 top 的差異</title>
      <link>https://blog.darkthread.net/blog/ps-vs-top-cpuload/</link>
      <guid>https://blog.darkthread.net/blog/ps-vs-top-cpuload/</guid>
      <pubDate>Tue, 30 Dec 2025 15:59:00 GMT</pubDate>
      <dc:creator><![CDATA[service@darkthread.net (Jeffrey Lee)]]></dc:creator>
      <content:encoded><![CDATA[分享處理智慧插座程式庫吃 CPU 問題學到的知識。
定期強迫重啟的計劃並沒有完全成功，原因是有時重啟後沒多久 CPU 就衝高，CPU 會一路飆高直到下回重啟。我決定換個戰術，使用 ps 指令定期查詢 CPU 使用狀況，發現 CPU 衝上來再觸發重啟動作。
今天巡田水時，發現 Docker 從昨天早上... <a href="https://blog.darkthread.net/blog/ps-vs-top-cpuload/">Read More</a>]]></content:encoded>
      <category>TIPS</category>
      <source url="http://feeds.feedburner.com/Darkthread">黑暗執行緒</source>
    </item>
  </channel>
</rss>