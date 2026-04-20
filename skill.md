# **🃏 十點半 (Ten and a Half) \- 遊戲開發技術規格書**

此文件詳細記錄了目前「十點半豪華版」的系統架構、核心邏輯、UI 控制流程，以及未來升級為「多人連線版 (Socket.io)」的擴充指南。供後續開發者接手或進行二次開發參考。

## **1\. 目前系統架構 (單機體驗版)**

目前專案採用 **單一檔案結構 (Single File Structure)**，將 HTML, CSS (Tailwind), 與 Vanilla JavaScript 整合在 index.html 中，適合快速原型驗證與單機邏輯測試。

### **1.1 技術堆疊 (Tech Stack)**

* **介面層 (HTML/DOM):** 原生 HTML5。  
* **樣式層 (CSS):** Tailwind CSS (透過 CDN) \+ 原生 CSS (\<style\>) 處理特殊動畫與絕對定位。  
* **邏輯層 (JS):** 原生 JavaScript (ES6+)，未引入任何框架 (Vue/React)。  
* **字體與資源:** Noto Sans TC (Google Fonts)。撲克牌與籌碼皆以純 CSS/DOM 動態生成，無外部圖片依賴。

### **1.2 模組拆解**

目前的 JavaScript 分為兩大核心物件：

1. **uiManager (UI 管理器):** 負責所有「視覺更新」。  
   * showScreen(): 處理首頁、大廳、遊戲畫面的切換。  
   * updateMoney(), updateDeckCount(), setSystemMessage(): 更新純文字數據。  
   * createCardElement(): 動態生成 CSS 撲克牌 DOM。  
   * animateDealCard(): **(核心動畫)** 計算發牌機到玩家手牌區的相對座標，並利用 CSS transition 執行動畫。  
   * flipCard(): 將暗牌翻開。  
2. **game (遊戲核心引擎):** 負責所有「狀態與規則計算」。  
   * initGame(), startRound(): 遊戲初始化與單局重置。  
   * generateDeck(), shuffleDeck(), drawCard(): 牌組管理 (支援多副牌與洗牌閾值)。  
   * calcPoints(), checkSpecial(): 點數計算與牌型判定 (五龍、十點半、爆牌)。  
   * startBettingPhase(), startDealingPhase(), playTurn(): 回合流程控制。  
   * botAIAction(): 簡單的 AI 決策邏輯。  
   * resolveRound(): **(核心邏輯)** 局末結算，計算莊家與閒家勝負，處理特殊牌型賠率，更新金幣。

## **2\. 核心邏輯流程圖**

一局遊戲的完整生命週期如下：

\[準備階段\] \-\> 輪替莊家 \-\> 初始化所有人狀態 (手牌清空、下注歸零)  
   |  
\[下注階段\] \-\> 閒家選擇籌碼 \-\> 莊家等待 \-\> 真人玩家按「確認下注」  
   |  
\[發牌階段\] \-\> 輪流發牌 (每人一張暗牌) \-\> 真人玩家可見自己的暗牌  
   |  
\[行動階段\] (由閒家開始，最後是莊家)  
   |-- 如果是 AI \-\> 執行 \`botAIAction()\` \-\> 點數 \< 7 要牌，否則停牌/隨機。  
   |-- 如果是真人 \-\> 啟動 15 秒倒數 \-\> 等待 \`playerHit()\` 或 \`playerStand()\`  
   |-- 爆牌、五龍、十點半 \-\> 強制結束該回合。  
   |  
\[結算階段\] (\`resolveRound\`)  
   |-- 翻開所有人的暗牌。  
   |-- 逐一比對：莊家 vs 閒家 1, 莊家 vs 閒家 2...  
   |-- 判斷勝負 (平手莊贏、爆牌輸)。  
   |-- 結算金額 (五龍/十點半 10 倍賠率)。  
   |-- 檢查破產 \-\> 顯示破產畫面或「下一局」按鈕。

## **3\. 遊戲規則細節 (目前實作版)**

1. **牌組設定：** 8 副牌 (416 張)，剩餘 20% 時自動觸發洗牌 (SHUFFLE\_THRESHOLD: 0.2)。  
2. **點數計算：** A \= 1 點，2-10 \= 原點數，J, Q, K \= 0.5 點。  
3. **特殊牌型與賠率：**  
   * **五龍：** 5 張牌且點數 \<= 10.5。賠率 **1:10**。  
   * **十點半：** 點數剛好 10.5。賠率 **1:10**。  
   * **普通：** 賠率 **1:1**。  
4. **勝負判定：**  
   * 雙方皆爆牌：莊家贏。  
   * 點數相同：莊家贏。  
   * 莊家大牌贏：閒家需賠付大牌倍數 (例如莊家五龍，閒家賠 10 倍)。  
5. **莊家輪替：** 房間內 4 人依序輪流坐莊 (currentDealerIndex \= (currentDealerIndex \+ 1\) % 4)。

## **4\. 未來升級：多人連線版 (Multiplayer) 技能需求**

如果你打算將這個專案升級為可以分享網址讓朋友一起玩的版本，你需要掌握以下技能與實作下列架構：

### **4.1 必備技能清單 (Skills Required)**

1. **Node.js & Express:** 建立後端伺服器，提供靜態檔案與 API。  
2. **Socket.io:** 處理全雙工即時通訊 (Real-time Communication)。這是連線遊戲的靈魂。  
3. **狀態管理 (State Management):** 在後端維護房間(Room)狀態，而不是在前端。

### **4.2 後端架構重構指南 (Server-side Refactoring)**

目前 game 物件的邏輯**必須全部移至 Node.js 後端**。前端只負責「送出指令」與「接收狀態並渲染動畫」。

* **後端職責 (Server):**  
  * 維護所有房間 (rooms) 與玩家 (users) 列表。  
  * 處理洗牌、發牌 (deck 不能存在前端，否則會被作弊)。  
  * 進行倒數計時 (setInterval 必須在 Server 跑，廣播剩餘時間給 Client)。  
  * 執行 resolveRound 結算金額，確保資料一致性。  
* **前端職責 (Client):**  
  * 監聽 Socket 事件：on('dealCard', ...)、on('updateTimer', ...)、on('roundResult', ...)。  
  * 發送 Socket 動作：emit('placeBet', 500)、emit('hit')、emit('stand')。  
  * 調用目前的 uiManager 進行畫面渲染。

### **4.3 建議的資料庫 (Database)**

若要讓玩家的金幣永久保存 (不因重整網頁而消失)，你需要導入資料庫：

* **輕量方案:** Firebase Realtime Database 或 Firestore (適合無後端基礎，直接用前端串接)。  
* **自建後端方案:** MongoDB 或 Redis (用來快速存取玩家的 Session 與錢包餘額)。

## **5\. 常見問題與維護筆記**

* **Q: 發牌動畫位置跑掉了？**  
  * A: animateDealCard 使用 getBoundingClientRect() 計算座標。如果視窗大小改變，請確保觸發重繪。目前已封鎖行動裝置縮放 (user-scalable=no) 來避免這個問題。  
* **Q: 莊家賠 10 倍導致錢變負數怎麼辦？**  
  * A: 目前邏輯較為簡化。正規賭場會實作「莊家當局最高賠付額」或是「閒家下注上限」來避免。後續開發時可在 resolveRound 中加入莊家餘額檢查機制。