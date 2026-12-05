# 小日子記帳

一個單檔 HTML 記帳小工具，含記帳頁與彙整分析頁。

## 功能

- **記帳**：支出／收入、分類、日期、備註；明細按日分組，可搜尋、篩選、編輯、刪除（可復原）；每月預算與進度條。
- **分析**：本月支出／收入／結餘／儲蓄率／日均支出（與上月比較）、分類圓環圖、每日支出、近六個月收支、星期分布、最大筆支出。
- **資料管理**：複製 CSV、貼上 CSV 匯入、清除範例或全部資料。

## 資料儲存

| 開啟方式 | 儲存位置 |
| --- | --- |
| Claude 桌面版安裝成 App | SQLite 檔 `~/Desktop/TEST2/ledger.sqlite`（透過 sql.js） |
| 在 Claude 中以網頁開啟 | 帳號內的私人雲端資料 |
| 直接用瀏覽器開 `index.html` | 瀏覽器 localStorage |

### SQLite 結構

```sql
CREATE TABLE transactions(
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL CHECK(type IN ('in','out')),
  category TEXT NOT NULL,
  amount REAL NOT NULL,
  date TEXT NOT NULL,          -- YYYY-MM-DD
  note TEXT DEFAULT '',
  sample INTEGER DEFAULT 0,
  created_at INTEGER
);
CREATE INDEX idx_tx_date ON transactions(date);
CREATE TABLE settings(key TEXT PRIMARY KEY, value TEXT);  -- budget
```
