# 特教服務紀錄站（個人版）

資源班間接服務的紀錄工具：記錄每次服務、統計次數與時數、匯出 Excel 或 PDF。

**開啟網址：<https://andice0107.github.io/sped-service-record/>**

## 怎麼使用

第一次開啟時，選擇紀錄要存在哪裡：

| 存放位置 | 可以用的裝置 | 說明 |
| --- | --- | --- |
| 自己的 Google 雲端硬碟 | 電腦、平板、手機 | 登入自己的 Google 帳號，再選雲端硬碟裡的資料夾。不用安裝軟體，換裝置登入同一個帳號就能接著用。 |
| 電腦裡的資料夾 | 電腦版的 Chrome 或 Edge | 不用登入。瀏覽器詢問是否允許編輯檔案時，選「允許」。 |
| 這台裝置的瀏覽器 | 電腦、平板、手機 | 只適合試用，清除瀏覽資料就會消失。 |

- 按「新增紀錄」開始使用。每次存檔都會自動備份到同一個位置。
- 要換存放位置：按右上角的「存放位置」。紀錄檔、備份和匯出檔案會一起搬過去，也可以在雲端硬碟和電腦資料夾之間改換。
- 從 LINE 或 Facebook 點網址時，要先用 Chrome、Edge 或 Safari 開啟，才能登入 Google。
- 學校的 Google 帳號能不能登入，由學校的管理員決定。
- 不想用網址時，也可以下載 `index.html` 存在電腦裡直接開啟。這種方式不能登入 Google，但可以選電腦裡的資料夾。
- 其他說明在工具畫面下方的「使用說明」。

## 紀錄存在哪裡

- 紀錄只存在使用者選的位置，直接從瀏覽器存過去。這個網站沒有自己的伺服器，提供網站的人看不到任何人的紀錄。
- Google 登入只要求 `drive.file` 權限，看得到的只有這個工具建立的檔案，以及使用者親自選的資料夾。
- 詳細內容請看[隱私權說明](https://andice0107.github.io/sped-service-record/privacy.html)和[使用條款](https://andice0107.github.io/sped-service-record/terms.html)。
- **這個儲存庫是公開的，只放程式。請不要把紀錄檔、備份、匯出的檔案或任何學生資料放進來，也不要寫在問題回報裡。**

## 維護方式

- 整個工具就是 `index.html` 一個檔案，不需要編譯。服務項目、作法、匯出欄位等常改的內容，集中在檔案裡「設定區」的 `CONFIG`。
- 每次更新，把 `CONFIG.edition` 的版本號加一號，再推送到 `gh-pages` 分支。這是本儲存庫唯一的分支，GitHub Pages 會自動更新，通常幾分鐘內完成。
- Google 登入的設定在 `CONFIG.google`。`clientId` 是公開的用戶端 ID，不是密碼。網址改變時，Google Cloud 的「已授權的 JavaScript 來源」也要一起改。
- 紀錄檔格式是 `resource-service-v1`，和原「特教服務紀錄站」的 JSON 備份可以互相匯入。改欄位時要保留相容性。
- 測試只用假資料。
- 同一個 `github.io` 帳號底下的網站共用瀏覽器儲存空間，其他工具不要載入來路不明的外部程式。

## 來源與授權

- 欄位與操作流程參考原「特教服務紀錄站」（<https://sped-services-tp.web.app/>），程式重新撰寫。
- 內建的國定假日與補假：行政院人事行政總處「政府行政機關辦公日曆表」（[政府資料開放平臺](https://data.gov.tw/dataset/14718)，政府資料開放授權條款第 1 版）。內建年度以外的假日，開啟時從 [ruyut/TaiwanCalendar](https://github.com/ruyut/TaiwanCalendar) 讀取（創用 CC 姓名標示 4.0）。
- 使用的開源元件：Preact（MIT）、HTM（Apache-2.0）、Lucide 圖示（ISC，部分圖示為 MIT）。授權全文在 `licenses/`。
- 登入和選擇資料夾的視窗由 Google 提供，使用時才從 Google 載入。
