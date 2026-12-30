# 旅途手帳 Trip Planner（GitHub Pages 單檔版）— v3

自行設計的旅行規劃原型，功能方向參考 Just Our Trips（行程紀錄、花費統計、足跡地圖、回憶與分享），**未複製該站的版面文字與素材**。單一 `index.html`，無建置步驟，可直接放 GitHub Pages。

目標 repo：`abc89839834/Travel-Plan`（公開，Pages 已開通，線上 https://abc89839834.github.io/Travel-Plan/；正式版，空間版只當草稿）。

## v3 新增功能（2026-12-30，把空間版自 v2 以來的改動一次移植過來）

- **底部導覽＋首頁**：首頁歡迎區、底部導覽（首頁／我的旅行／願望清單／帳號）、第一次開啟的新手導覽（4 步，可跳過）。
- **浮動＋按鈕＋滿版表單**：行程細節頁右下角固定半透明 ＋ 按鈕（不可拖曳），點開選「新增行程項目」或「記一筆花費」；新增／編輯皆為滿版表單（✕／Esc 關閉、只上下滑動、390px 不溢出）。
- **行程卡片**：右上角 ≡ 把手可拖曳排序（指標拖曳＋方向鍵移動），拖曳後時間自動配合前後項目（例：09:00 與 11:00 之間變 10:00）；右下角編輯／刪除；點卡片看項目細節頁；完成打勾更新每日進度條。
- **每段前往方式與真實路線**：每段路可選前往方式（未設定／步行／騎自行車／騎機車／開車／計程車／大眾交通／搭飛機／其他），路線顏色依方式區分；足跡地圖與段間小地圖畫實際路線——步行／騎車／開車走 OSRM 實際道路（機車、計程車以開車路徑近似），大眾交通先查 Overpass 鐵軌（有鐵軌就沿鐵軌畫實線、標「鐵路路線＋實際距離」），找不到鐵軌改用開車路徑近似並標明「道路近似（非實際搭乘路線）」，都失敗才退回虛線直線；飛機維持虛線。路線幾何快取在瀏覽器 localStorage（`route_cache`），只在顯示地圖時抓。地圖左上角有「⤢ 顯示全部」按鈕；所有地圖的資訊（i）按鈕都在左上角，足跡地圖的排在「顯示全部」下方。
- **16 項 Just Our Trips 參考做法**：日期切換與時間軸卡片、項目細節頁、段間小地圖與交通時間彈窗（前往方式＋預估分鐘數＋Google 地圖連結）、候選店家、目的地欄位、每日天氣／住宿／進度條／旅遊日記／一鍵匯入（從願望清單或另一趟行程）、足跡地圖逐日篩選與分類圖釘（含順序編號）及未定位清單、費用四頁籤（總覽／明細／退稅／結算）、成員邀請與活動紀錄（活動紀錄僅存本機）、行程設定頁（背景主題、預算、收據保留天數、交通資訊開關）、兩步驟刪除（刪除旅行 → 永久刪除）。
- **收據封存轉文字**：花費可附收據照片、可標記退稅；行程設定頁封存時，以 Tesseract.js（本機辨識、照片不上傳）把收據轉成文字，先給使用者確認改好再存，結構化資料（金額、日期、品項、分類、付款人、備註）為準，OCR 只當參考；退稅未完成的收據照片保留到退稅完成；封存後行程唯讀（結算標記除外），取消封存不恢復已刪照片。OCR 引擎尚未最終定案（Tesseract 與 PaddleOCR tiny 待比較），程式裡以 `OCR_ENGINE` 常數標示。
- **費用個人應負擔總覽**：總覽上方「總覽範圍」下拉框，預設全部成員；選成員後以應負擔份額為基準，顯示應負擔總額與佔全團百分比、六分類金額與占比及長條、逐筆分攤明細，下方有先付總額與多付／少付差額（參考）。
- **願望清單**：記下想去的地方，可一鍵匯入到某一天的行程；Firebase 模式存在 `users/{uid}` 文件的 `wishes` 欄位（規則只允許讀寫本人文件）。
- **靜態架構的改法**（與空間版不同之處）：空間版是 fullstack（server 端資料庫），靜態版是單一 `index.html`＋Firebase JS SDK 直連；`route_cache` 改放瀏覽器 localStorage、`settlementDone` 沿用 Firestore 文件欄位、活動紀錄僅存本機、每日天氣／住宿／日記與行程設定存在行程文件（Firebase 模式只有擁有者可改，規則如此）、願望清單存在使用者文件。
- **內建 Firebase 設定＋規則允許名單**（2026-12-30）：Couple-Test 的 Firebase 設定已寫進 `index.html` 的 `DEFAULT_CFG` 當預設，任何瀏覽器打開預設就是 Firebase 模式（Google 登入＋Firestore）；設定頁仍可填自訂設定覆蓋（只存在該瀏覽器的 localStorage）。登入允許名單只有一份，放在 `firestore.rules` 的 `isAllowlisted()`（本機檔案，不推上 GitHub，部署時從本機貼到 Firebase Console）：只有名單內的 Google 帳號能讀寫行程與使用者資料，名單外帳號登入後讀取會被規則拒絕，App 會顯示權限被拒訊息並提供登出；以後新增成員只改規則這一處，網頁不用改。Firebase Web 設定是公開給前端用的，安全靠 Firestore 規則在擋，不靠這組設定保密。

## v2 新增功能

### 1. 地點搜尋（Nominatim，不用 Google Places）

- 每日行程表新增項目時，先在「搜尋地點」欄位輸入店家或景點名稱，點「搜尋」後列出最多 5 個結果（名稱＋完整地址），點一個就帶入地點名稱與經緯度，並顯示小地圖預覽＋「位置：緯度, 經度」＋「清除位置」按鈕。
- 搜尋只在**點按鈕時**呼叫一次（不隨打字逐字查），遵守 Nominatim 使用政策；無結果與連線失敗都會顯示 plain 訊息。
- **為什麼不用 Google Places API**：它需要 API Key 與計費帳單，單檔原型不適合；Nominatim（OpenStreetMap）免費、免 Key，搜尋品質對店家／景點名稱已足夠。地圖圖磚同樣用 OpenStreetMap。
- 手動填經緯度仍保留（搜尋不到或想自己填時用）。

### 2. 花費：誰先付錢／如何分／結算（分帳）

- 花費欄位新增：`note`（備註）、`paidBy: [{key, amount}]`（誰先付錢，可多人、個別自訂金額）、`split: {mode, shares, amounts}`（如何分）。
- **誰先付錢**：多選成員 chips，點已選成員可改各付多少；畫面即時顯示「已分配 X / 總額 Y，剩下 Z」，合計不等於總額時不能儲存；「一人全付」按鈕把全額算給第一位已選成員；只有一位付款人時，輸入金額後預設由他付全額。
- **如何分**：三種模式——均分／按份數（− / ＋ stepper，金額自動按份數算，餘數歸第一位）／自訂金額（每人金額欄，合計須等於總額）。預設為全體成員均分。
- 花費列表每筆顯示誰先付（例如「成員3 先付 TWD 1,570」）與每人分攤（均分時顯示「每人 TWD 392.5」），花費可編輯。
- **結算**：在行程細節頁（行程列表也有入口說明），**分幣別各自結算、絕不換算**。先算每人淨額（付了多少 − 分到多少），再用貪心最少轉帳列出「A 付給 B NT$X」；每筆轉帳可標記已付，狀態存在 `trips/{tripId}.settlementDone`（演示 localStorage／Firebase 欄位）；結餘皆為 0 或全部轉帳皆標記已付時顯示「全部結清 ✓」，另有「重設結清紀錄」按鈕。
- 舊花費相容：沒有 `paidBy`／`split` 的舊資料，視為登入者付全額、全體成員均分。

## 檔案

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 全部功能：登入、行程、每日行程表、花費、足跡地圖、成員、Firebase 設定 |
| `firestore.rules` | Firestore 安全規則（見下；本機檔案，部署時從本機貼到 Firebase Console，不推上 GitHub） |
| `.nojekyll` | 停用 GitHub Pages 的 Jekyll 處理 |
| `README.md` | 本文件 |

## 本機開啟 / GitHub Pages

- 本機：直接用瀏覽器開啟 `index.html` 即可（地圖與 Firebase CDN 需要網路）。
- GitHub Pages：把 `index.html`、`README.md`、`.nojekyll` 推到 repo 的 `main` 分支根目錄（`firestore.rules` 不推上 GitHub，部署時從本機貼到 Firebase Console）→ Settings → Pages → Source 選 `Deploy from a branch`、`main`、`/(root)` → 網址為 `https://abc89839834.github.io/Travel-Plan/`。
- **注意**：Google 登入（redirect／popup）需要把實際網域（例如 `abc89839834.github.io`）加進 Firebase Authentication「授權網域」，否則會被拒；Couple-Test 已加好。

## 功能

- 登入頁：深藍星空畫面。Firebase 模式顯示「使用 Google 登入」按鈕（登入後由 Firestore 規則檢查是否在允許名單內）。
- 演示模式（內建設定被清掉或 Firebase SDK 載入失敗時才會出現）：輸入 Email 後點「寄送驗證碼（演示）」，驗證碼**直接顯示在畫面**，輸入即登入；演示資料只存在本機、不上雲端。
- 行程：新增／編輯／刪除、封面顏色、起訖日期。內建一筆標示清楚的**範例行程「阿里山三天兩夜（2026-12-25～27）」**，可直接刪除。
- 每日行程表：日期、開始／結束時間、地點、類別、經緯度、備註、連結、金額、照片、候選店家、前往方式與預估分鐘數；**地點可用 Nominatim 搜尋店家／景點名稱後點選帶入經緯度**，也可手動填寫或貼 Google 地圖連結；卡片右上角 ≡ 把手可拖曳排序，點卡片看細節；每日有天氣／住宿／完成進度條／旅遊日記／一鍵匯入。
- 花費：項目、類別、金額、幣別（TWD / USD / JPY / HKD / EUR / KRW），類別長條統計、各幣別合計（不同幣別不換算加總）；**每筆花費有「誰先付錢」（多人個別金額）與「如何分」（均分／按份數／自訂金額），行程細節頁有分幣別「結算」**（淨額、建議轉帳、可標記已付、全部結清）。
- 足跡地圖：Leaflet + OpenStreetMap 圖磚，標記行程表有經緯度的地點（圖釘依分類上色、標當天順序編號，可逐日篩選）；路段畫實際道路或鐵軌（見 v3），左上角有「⤢ 顯示全部」按鈕；圖磚載入失敗時下方仍有地點列表與未定位清單。
- 花費：項目、類別、金額、幣別（TWD / USD / JPY / HKD / EUR / KRW），類別長條統計、各幣別合計（不同幣別不換算加總）；**每筆花費有「誰先付錢」（多人個別金額）與「如何分」（均分／按份數／自訂金額），行程細節頁有分幣別「結算」**（淨額、建議轉帳、可標記已付、全部結清）；總覽可切換各成員應負擔；可附收據照片、標記退稅；費用分總覽／明細／退稅／結算四頁籤。
- 成員：成員列表、邀請表單。
- 設定頁：Firebase 設定表單、Firestore 集合設計、接線步驟摘要。
- 資料在演示模式存在 localStorage；填入 Firebase 設定後改用 Firestore `onSnapshot` 即時同步，離線時顯示「未同步」並回退本機資料。

## ⚠️ 演示登入警告（原型限制，先讀這段）

- 演示驗證碼顯示在畫面上，**不是真的認證**；演示模式只存在本機、不上雲端，角色控管不強制執行。
- 登入允許名單只在 Firestore 規則裡（`firestore.rules` 的 `isAllowlisted()`，本機檔案、不推上 GitHub）：名單外的 Google 帳號登入後，讀取行程會被規則拒絕，App 顯示「此帳號不在允許名單內」並提供登出；以後新增成員只改規則這一處。
- 演示模式下，成員的擁有者／可編輯／只能看**不強制執行**，只是顯示。
- 在 Firebase 接好之前，**請勿放真實敏感資料、請勿公開分享連結、請勿邀請真實成員**。

## Firebase 接線（完整步驟）

### 1. 建立 Firebase 專案

1. 到 [Firebase Console](https://console.firebase.google.com/) → 建立專案，取一個專案名稱。
2. 專案建立後，左側「建置」→ **Authentication** →「開始使用」。
3. 「登入方式」→ 啟用 **Google**（只開 Google 登入，不開 Email／Password，較安全；Email Link 已停用）。
4. 左側「建置」→ **Firestore Database** →「建立資料庫」→ 選 **正式模式**（production mode，先用 `firestore.rules` 鎖住，不要用測試模式長期開放）→ 選位置（建議 `asia-east1` 或就近區域）。
5. 左側「專案設定」→「一般」→「你的應用程式」→ 新增 **Web 應用程式 `</>`**，記下 `firebaseConfig` 六個欄位：`apiKey`、`authDomain`、`projectId`、`storageBucket`、`messagingSenderId`、`appId`。本版已把 Couple-Test 的設定寫進 `index.html` 的 `DEFAULT_CFG` 當內建預設（Firebase Web 設定是公開給前端用的，安全靠 Firestore 規則在擋）；如需改用其他專案，再到網頁「設定」頁填自訂設定覆蓋。

### 2. 在本頁改用其他專案設定（覆蓋內建設定，非必要）

打開網頁 → 登入後到「設定」頁 → 把六個欄位貼上 →「儲存設定並切換模式」。覆蓋的設定只存在該瀏覽器的 localStorage；「清除設定」會恢復內建設定。

### 3. 部署 firestore.rules

```bash
# 需先安裝 Firebase CLI 並登入
npm install -g firebase-tools
firebase login
firebase init firestore   # 選現有專案；出現覆蓋提示時，保留本目錄的 firestore.rules
firebase deploy --only firestore:rules
```

或在 Firebase Console → Firestore Database →「規則」頁籤，把 `firestore.rules` 內容貼上並發佈。**注意：如果這個 Firebase 專案同時給其他程式用（例如 Travel_Page），不要直接覆蓋整份規則——請把本檔案的規則與現有規則合併，否則會蓋掉另一邊的權限。**

規則摘要：

- 只有登入者可讀寫**自己是成員**的行程：行程列表讀取認行程文件本身的 `memberUids` 陣列（查詢用 `where('memberUids','array-contains',uid)`，前端再依 `createdAt` 排序，不需複合索引）；建立行程時 `memberUids` 為 `[建立者 uid]`，被邀請者加入時把自己加進去。子集合（行程表／花費／成員）讀寫仍以 `trips/{tripId}/members/{uid}` 存在為準。
- 行程基本資料只有擁有者可改／刪；**例外：擁有者／可編輯者可只改 `settlementDone` 一個欄位**（標記結算轉帳已付），其他欄位仍只有擁有者可改——v2 新增此條，否則可編輯成員點「標記已付」會被擋下。花費文件的 `paidBy`／`split`／`note` 欄位不受規則限制（花費本來就是擁有者／可編輯者可寫）。
- `members` 寫入僅擁有者；或被邀請者本人憑待確認邀請（`invites/{email}` 狀態 pending）加入時建立自己的文件。
- `members` 文件 ID 必須等於該成員的 uid，且 email 必須等於其驗證過的 token email。
- `role` 只能是 `owner` / `editor` / `viewer`。
- 每日行程表與花費：成員可讀，擁有者／可編輯者可寫；只能看者不可寫。

### 4. 把網域加進授權網域

Firebase Console → Authentication →「設定」→「授權網域」→ 新增 `abc89839834.github.io`（以及本機測試用的 `localhost`，如需要）。

### 5. 登入流程（Google 登入，規則檢查允許名單）

1. 在登入頁點「使用 Google 登入」（手機用 redirect 回跳，桌機用 popup）。
2. 選 Google 帳號完成登入，回到本頁即完成登入。
3. 登入狀態由 `onAuthStateChanged` 維持；登入者的 Email / uid 一律來自驗證過的 Firebase 帳號（`currentUser` / ID token），**絕不以使用者自行輸入的 Email 當身分**。允許名單由 Firestore 規則檢查（`isAllowlisted()`）：名單外的帳號登入後讀取會被拒絕，App 顯示權限被拒訊息並提供登出。

### 6. 邀請成員流程（Firebase 模式）

1. 行程擁有者在「成員」頁輸入對方 Email 與角色 → 建立 `trips/{tripId}/invites/{email}`（狀態 pending）。
2. 對方用**同一個 Email 的 Google 帳號**登入（須先加進 `firestore.rules` 的允許名單並重新部署規則）。
3. 對方進該行程的「成員」頁，點「以驗證過的身分加入此行程」→ 以自己的 uid 建立 `trips/{tripId}/members/{uid}`，邀請改為 accepted。
4. 之後角色判斷一律查該 members 文件；離開／移除成員由擁有者刪除該文件。

## 接線第一步（最重要）

把身分從「演示 Email」換成 Firebase ID token / `currentUser`，並**重新檢查每一個角色判斷**（`myRole()`、`canEdit()`、寫入分流、邀請加入）。本檔案已按此實作：演示模式的 Email 只做畫面標示，不參與任何權限判斷；Firebase 模式的成員 uid / email 皆取自 `currentUser`。

## Firestore 集合設計

```
users/{uid}
  email, displayName, createdAt
trips/{tripId}
  title, startDate, endDate, cover, ownerUid, createdBy, createdAt,
  settlementDone: { TWD: ["付款人key|收款人key", ...], ... }
trips/{tripId}/members/{uid}
  uid, email, role (owner|editor|viewer), joinedAt
trips/{tripId}/invites/{email}
  email, role, invitedBy, status (pending|accepted), createdAt
trips/{tripId}/itinerary/{itemId}
  date, time, place, category, lat, lng, createdAt
trips/{tripId}/expenses/{expenseId}
  date, category, item, amount, currency, note, createdAt,
  paidBy: [{key, amount}],
  split: {mode: 'equal'|'shares'|'amounts', shares: [{key, shares}], amounts: [{key, amount}]}
```

## 已知限制

- 已在 Couple-Test 專案實測（2026-12-30）：Google 登入、Firestore 同步、memberUids 查詢皆通過；登入允許名單改由 Firestore 規則強制執行（`firestore.rules` 的 `isAllowlisted()`，網頁不再放 Email），新版規則尚未部署，未在真實手機上測陌生帳號被拒的流程。
- Leaflet 地圖圖磚需連網載入 OpenStreetMap；離線時顯示地點列表。
- 刪除行程在 Firebase 模式下不做遞迴刪除子集合（避免誤刪），請在 Firestore Console 刪除。
- 圖片／照片上傳尚未實作（回憶功能留待下一版接 Firebase Storage）。
