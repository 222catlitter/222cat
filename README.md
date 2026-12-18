# 943貓砂官網下單頁

- `index.html`：客人下單的前台
- `admin.html`：收款、出貨的後台

這兩個檔案是網頁本身。讀寫 Google 試算表由 Apps Script 處理（程式不放在這裡，因為裡面有後台密碼和匯款帳號）。

## 開啟網址
1. Settings → General → 最下面 Change repository visibility → 改成 Public
2. Settings → Pages → Branch 選 `main`、資料夾 `/ (root)` → Save
3. 幾分鐘後網址是 https://943good-dot.github.io/943-cat-litter-shop/

## 接上試算表
Apps Script 部署完成後，把 `index.html` 和 `admin.html` 裡的 `var API_URL = '';` 改成部署網址（`…/exec`）。
沒填之前是預覽模式，資料是範例，下單不會真的送出。
