# 旅途手帳 Trip Planner（GitHub Pages 單檔版）— v2

自行設計的旅行規劃原型，功能方向參考 Just Our Trips（行程紀錄、花費統計、足跡地圖、回憶與分享），**未複製該站的版面文字與素材**。單一 `index.html`，無建置步驟，可直接放 GitHub Pages。

目標 repo：`abc89839834/Travel-Plan`（由使用者開設並授權；本交付只備好檔案，**不自行推上 GitHub**）。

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
| `firestore.rules` | Firestore 安全規則（見下） |
| `.nojekyll` | 停用 GitHub Pages 的 Jekyll 處理 |
| `README.md` | 本文件 |

## 本機開啟 / GitHub Pages

- 本機：直接用瀏覽器開啟 `index.html` 即可（地圖與 Firebase CDN 需要網路）。
- GitHub Pages：把這三個檔案推到 repo 的 `main` 分支根目錄 → Settings → Pages → Source 選 `Deploy from a branch`、`main`、`/(root)` → 網址為 `https://abc89839834.github.io/Travel-Plan/`。
- **注意**：Firebase Email Link 登入時，必須把實際網域（例如 `abc89839834.github.io`）加進 Firebase Authentication「授權網域」，否則登入連結會被拒。

## 功能

- 登入頁：深藍星空畫面，Email 輸入。
- 演示模式（未填 Firebase 設定）：輸入 Email 後點「寄送驗證碼（演示）」，驗證碼**直接顯示在畫面**，輸入即登入。
- 行程：新增／編輯／刪除、封面顏色、起訖日期。內建一筆標示清楚的**範例行程「阿里山三天兩夜（2026-12-25～27）」**，可直接刪除。
- 每日行程表：日期、時間、地點、類別、緯度／經度；**地點可用 Nominatim 搜尋店家／景點名稱後點選帶入經緯度**，也可手動填寫。
- 花費：項目、類別、金額、幣別（TWD / USD / JPY / HKD / EUR / KRW），類別長條統計、各幣別合計（不同幣別不換算加總）；**每筆花費有「誰先付錢」（多人個別金額）與「如何分」（均分／按份數／自訂金額），行程細節頁有分幣別「結算」**（淨額、建議轉帳、可標記已付、全部結清）。
- 足跡地圖：Leaflet + OpenStreetMap 圖磚，標記行程表有經緯度的地點；圖磚載入失敗時下方仍有地點列表。
- 成員：成員列表、邀請表單。
- 設定頁：Firebase 設定表單、Firestore 集合設計、接線步驟摘要。
- 資料在演示模式存在 localStorage；填入 Firebase 設定後改用 Firestore `onSnapshot` 即時同步，離線時顯示「未同步」並回退本機資料。

## ⚠️ 演示登入警告（原型限制，先讀這段）

- 演示驗證碼顯示在畫面上，**任何能打開頁面的人都看得到**，也能用任意 Email 登入。它不是真的認證。
- 演示模式下，成員的擁有者／可編輯／只能看**不強制執行**，只是顯示。知道受邀成員 Email 的人有可能先冒用該身分。
- 在 Firebase 接好之前，**請勿放真實敏感資料、請勿公開分享連結、請勿邀請真實成員**。

## Firebase 接線（完整步驟）

### 1. 建立 Firebase 專案

1. 到 [Firebase Console](https://console.firebase.google.com/) → 建立專案，取一個專案名稱。
2. 專案建立後，左側「建置」→ **Authentication** →「開始使用」。
3. 「登入方式」→ 啟用 **電子郵件連結（無密碼登入）**（Email Link）。
4. 左側「建置」→ **Firestore Database** →「建立資料庫」→ 選 **正式模式**（production mode，先用 `firestore.rules` 鎖住，不要用測試模式長期開放）→ 選位置（建議 `asia-east1` 或就近區域）。
5. 左側「專案設定」→「一般」→「你的應用程式」→ 新增 **Web 應用程式 `</>`**，記下 `firebaseConfig` 六個欄位：`apiKey`、`authDomain`、`projectId`、`storageBucket`、`messagingSenderId`、`appId`。**不要把這些值寫進公開 repo 的程式碼**，在網頁「設定」頁填入即可（只存在使用者裝置的 localStorage）。

### 2. 在本頁填入設定

打開網頁 → 登入後到「設定」頁 → 把六個欄位貼上 →「儲存設定並切換模式」。頁面會自動改用 Firebase。

### 3. 部署 firestore.rules

```bash
# 需先安裝 Firebase CLI 並登入
npm install -g firebase-tools
firebase login
firebase init firestore   # 選現有專案；出現覆蓋提示時，保留本目錄的 firestore.rules
firebase deploy --only firestore:rules
```

或在 Firebase Console → Firestore Database →「規則」頁籤，把 `firestore.rules` 內容貼上並發佈。

規則摘要：

- 只有登入者可讀寫**自己是成員**的行程（`trips/{tripId}/members/{uid}` 存在）。
- 行程基本資料只有擁有者可改／刪；**例外：擁有者／可編輯者可只改 `settlementDone` 一個欄位**（標記結算轉帳已付），其他欄位仍只有擁有者可改——v2 新增此條，否則可編輯成員點「標記已付」會被擋下。花費文件的 `paidBy`／`split`／`note` 欄位不受規則限制（花費本來就是擁有者／可編輯者可寫）。
- `members` 寫入僅擁有者；或被邀請者本人憑待確認邀請（`invites/{email}` 狀態 pending）加入時建立自己的文件。
- `members` 文件 ID 必須等於該成員的 uid，且 email 必須等於其驗證過的 token email。
- `role` 只能是 `owner` / `editor` / `viewer`。
- 每日行程表與花費：成員可讀，擁有者／可編輯者可寫；只能看者不可寫。

### 4. 把網域加進授權網域

Firebase Console → Authentication →「設定」→「授權網域」→ 新增 `abc89839834.github.io`（以及本機測試用的 `localhost`，如需要）。

### 5. 登入流程（Email Link）

1. 在登入頁輸入 Email → 點「寄送 Email 登入連結（Firebase）」。
2. 到信箱點連結，回到本頁即完成登入。
3. 登入狀態由 `onAuthStateChanged` 維持；登入者的 Email / uid 一律來自驗證過的 Firebase 帳號（`currentUser` / ID token），**絕不以使用者自行輸入的 Email 當身分**。

### 6. 邀請成員流程（Firebase 模式）

1. 行程擁有者在「成員」頁輸入對方 Email 與角色 → 建立 `trips/{tripId}/invites/{email}`（狀態 pending）。
2. 對方用**同一個 Email** 以 Email Link 登入。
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

- 本版未在真實 Firebase 專案上實測（無設定值可測）；填入設定後請先用測試行程驗證登入、同步與權限。
- Leaflet 地圖圖磚需連網載入 OpenStreetMap；離線時顯示地點列表。
- 刪除行程在 Firebase 模式下不做遞迴刪除子集合（避免誤刪），請在 Firestore Console 刪除。
- 圖片／照片上傳尚未實作（回憶功能留待下一版接 Firebase Storage）。
