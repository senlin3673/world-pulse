# 《世界脈動》蜂群出刊規格（SWARM_SPEC）

## 固定報刊識別
- **刊名**：世界脈動
- **固定主標題（不可更動）**：在每個時區的晨昏裡，靜靜閱讀世界與日常。
- **視覺風格**：日式和紙美學（`#F6F3EB` / `#1E1E1E` / `#264653` / `#B83B2A`）、12 方位機械時鐘「世界時區羅盤」、`Noto Serif TC` + `Noto Sans TC`。
- **最高紀律**：HTML／CSS／JS 程式碼**零註解**，畫面中**無任何操作教學提示字**。

---

## 蜂群編制（共 9 位 Worker，分 4 波執行）

### Wave 1｜平行採訪組（6 位，每人負責 2 區）
1. `reporter-global-us`：世界（`UTC`）、美國（`America/New_York`）
2. `reporter-uk-de`：英國（`Europe/London`）、德國（`Europe/Berlin`）
3. `reporter-fr-eu`：法國（`Europe/Paris`）、歐洲（`Europe/Brussels`）
4. `reporter-jp-kr`：日本（`Asia/Tokyo`）、南韓（`Asia/Seoul`）
5. `reporter-tw-au`：台灣（`Asia/Taipei`）、澳洲（`Australia/Sydney`）
6. `reporter-sa-af`：南美（`America/Sao_Paulo`）、非洲（`Africa/Johannesburg`）

#### 採訪規範
- 每區 3–4 則，發布時間須在 **72 小時內**，必須實讀全文後以繁體中文撰寫。
- 1 則頭條（`is_headline: true`，170–210 字），其餘約 95–115 字。
- 每區須含 1–2 則觀光、民生、交通、藝文或氣候生活題材。
- 非台灣 11 區皆須包含 **1 則 `category: "台灣連結"`**。

---

### Wave 2｜來源與立場稽核員（1 位：`source-auditor`）
在總編彙整前執行三項硬性稽核，不合格即退回 Wave 1 替換：
1. **當地直採原則**：非「台灣連結」新聞**嚴禁**使用台灣媒體（CNA、UDN、PTS 等）轉述外電，必須直採當地一線媒體或官方新聞室。
2. **多樣性上限**：同一區域內，**同一家媒體最多只能選 2 則**。
3. **權威白名單**：嚴禁小眾部落格或商業服務網站。
   - **世界／美國**：AP News、Reuters、NPR、PBS NewsHour、WSJ、USA Today
   - **英國**：The Guardian、ITV News、Sky News、Ofcom / GOV.UK（BBC／Reuters 若可讀優先）
   - **德國**：DW、Tagesschau、Deutscher Bundestag、The Guardian（最多 1 則）
   - **法國**：France 24、RFI、Le Monde、Élysée、Service Public
   - **歐洲**：Euronews、European Commission、The Guardian Europe
   - **日本**：The Japan Times、Nippon.com / Jiji Press、NHK、Kyodo News
   - **南韓**：Yonhap News、The Korea Herald、Korea Times
   - **台灣**：中央社 CNA、公視新聞網 PTS、聯合新聞網 UDN
   - **澳洲**：ABC News Australia、SBS News、The Guardian Australia、Herald Sun
   - **南美**：Agência Brasil、Buenos Aires Times、MercoPress
   - **非洲**：Africanews、News24、Daily Maverick

---

### Wave 3｜總編輯彙整組（1 位：`chief-editor`）
1. 跨 12 區去重與地理邊界核查（`uk`/`de`/`fr` 與 `eu` 不得重疊）。
2. 讀取 `issues/manifest.json` 取得最新期號並 `+1`，覆寫 `data/issue.json`。
3. 將最新 `data/issue.json` 內嵌至 `index.html`，另存快照至 `issues/YYYY-MM-DD.html`，並將本期插入 `issues/manifest.json` 最上方。

---

### Wave 4｜品管驗收與部署（1 位：`qa-inspector`）
1. 無頭瀏覽器實測桌機（`1280×900`）與手機（`375×812`）：0 JS 錯誤、0 水平溢位、12 方位羅盤／閱讀視窗／往期日報切換正常。
2. 確認程式碼零註解後，commit 並 push 至 `senlin3673/world-pulse`（`main`）。
