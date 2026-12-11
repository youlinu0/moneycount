# moneycount

記帳日常網頁版，可直接透過 GitHub Pages 使用。

## 網頁功能

- 記錄收入與支出、日期、分類、子分類、備註及數字金額
- 收支紀錄依日期分組，並可點選日期欄位修改日期
- 按月份查看收入、支出與結餘
- 月支出圓餅圖可點選分類查看子分類，子分類占比超過 10% 會直接標在圖上
- 上月比較與每日支出月曆；月曆依固定消費門檻顯示色階
- 新增記帳時可快速選擇今天、昨天或前天
- Gemini AI 問答及需確認後才套用的記帳變更
- Google 登入後將記錄同步到 Cloud Firestore
- 第一次登入時，將此瀏覽器原有且尚未匯入的記錄加入帳號

## Firebase 設定

Firebase 專案需啟用 Google Authentication、建立 Cloud Firestore，並在 Firestore Rules 發布 `firestore.rules` 的內容。資料存放於 `users/{uid}/entries/{entryId}`，規則限制使用者只能存取自己的資料。

## Python 本機版

執行 `python money.py`，再開啟 http://127.0.0.1:8000。Python 版本使用程式旁的 SQLite 資料庫。
