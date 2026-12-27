# 占心 STAR FATE｜星命籤

深色星空風格的占星／命理網站，結合單人占卜、雙人合盤與會員系統，提供娛樂與自我探索的完整體驗。

## 功能

- **單人占卜**：命運之星、每日運勢、星座／生肖／血型解析
- **雙人合盤（OUR FATE）**：雙人關係解析，含匯聚動畫效果
- **探索內容**：10 個分類、50 篇繁體中文文章（標題、摘要、正文、思考問題）
- **付費報告**：個人深度命盤、感情解析、雙人關係、年度趨勢、人生方向探索，含產品詳情、訂單確認與付款流程頁
- **會員系統**：註冊／登入，支援 Google OAuth
- **後台管理**：admin 管理介面

## 技術

- 前端：HTML / CSS / JavaScript（全站 UTF-8、zh-TW）
- 後端：Node.js（`server.js`）
- 資料庫：Prisma schema 與 migrations（`prisma/`）
- 登入：Google OAuth（Client Secret 僅存於伺服器環境變數）

## 啟動方式

純前端預覽：

```bash
python -m http.server 8000
# 開啟 http://localhost:8000/
```

完整功能（Google OAuth / API）：

```bash
npm install
# 設定環境變數：GOOGLE_CLIENT_ID、GOOGLE_CLIENT_SECRET、GOOGLE_REDIRECT_URI、SESSION_SECRET
npm start
```

## 注意事項

- 測試付款僅允許開發環境（localhost），正式環境需串接正式金流
- 星命籤內容屬娛樂、自我探索與反思用途，不是醫療、法律或財務專業建議

## 作者

胡安格 HUNAG — 唱歌的人 × 做軟體的人（Taiwan）
網站・系統・AI 工具開發接案中，合作請私訊 Instagram [@hunagsing](https://www.instagram.com/hunagsing/)
## 付款與響應式導覽

- 正式站不提供手動「已付款」勾選解鎖；結帳送出後須經付款頁流程處理，測試付款僅限 localhost 開發環境。
- 螢幕寬度 768px 以下顯示漢堡選單按鈕（`script.js` 注入、`style.css` 樣式），可展開／收合主導覽，並支援點選連結、Esc 與放大視窗時自動關閉。
