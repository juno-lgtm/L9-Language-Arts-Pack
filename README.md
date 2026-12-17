# L9-Language-Arts-Pack

Lesson 9 · The Story behind Eponyms — Language Arts Pack 數位互動版。

**學生連結：** https://juno-lgtm.github.io/L9-Language-Arts-Pack/

## 登入（Firebase）

- 頁首「使用 Google 登入」，用既有的免費 Spark Firebase 專案
  `lesson-8-ban-doh-digital-quiz`（和 Lesson 8 / Lesson 9 測驗同一個，不另外收費）。
- 學生登入後，作答進度自動同步到 Firestore `l9PackProgress/{uid}`：
  班級、座號、姓名、Email、答對率、各部分分數、首次檢查分數、
  看過答案的部分、GEPT 自評、是否已按交作業、作答內容、最後活動時間。
  同步有 debounce（停下來約 4 秒後送出）。
- 未登入也能作答，紀錄存在裝置的瀏覽器；最後的「交作業」Google Sheet
  表單照常運作，不受登入影響。
- 老師帳號登入不會被當成學生同步。

## 老師版介面

只有老師帳號 `juno@cmsh.cyc.edu.tw` 登入時才看得到：

- 頁首「教師模式（顯示答案）」按鈕（學生看不到）
- 導覽列「老師版 Teacher」連結
- 頁面上方的 **老師版 Teacher Dashboard**：
  - 統計：已同步學生數、平均答對率、已按交作業人數、看過答案人數
  - 即時更新（Firestore onSnapshot），學生作答時表格自己刷新
  - 依班級篩選（高一丁／高一己／未填）、搜尋姓名／座號／Email、
    依班級＋座號／最後活動／答對率排序
  - 每位學生一列：答對率進度條、各部分分數、看過答案的部分、
    交作業狀態、最後活動；點一列展開該生的分數摘要與作答內容
  - 「匯出 CSV」（含各部分分數，可用 Excel 開）
  - 「顯示全部答案」開關（同教師模式）

學生看不到其他學生的進度；老師版區塊在學生與未登入狀態下完全隱藏。

## Firebase 規則（老師需加一次）

到 Firebase Console → Firestore Database → Rules，在既有規則裡加上
（和 `handoutProgress` 那段並排，不要刪掉舊的）：

```js
match /l9PackProgress/{uid} {
  allow read: if request.auth != null
    && (request.auth.uid == uid || request.auth.token.email == 'juno@cmsh.cyc.edu.tw');
  allow write: if request.auth != null && request.auth.uid == uid;
}
```

在這條規則發布之前，登入本身可以成功，但進度同步會被擋下，
頁面上會顯示「同步暫停」提示，作答與交作業仍照常。
若 Firestore 目前是全開放的課堂規則，則不用加也能同步，
但仍建議改成上面這種限定本人的規則。

## 上課前試一次

1. 用學生帳號打開連結 → Google 登入 → 填班級座號 → 做幾題並按檢查。
2. 用老師帳號登入 → 看老師版有沒有出現那位學生 → 點開該列 →
   試「顯示全部答案」和「匯出 CSV」。
