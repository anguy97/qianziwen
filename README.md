# 千字文｜GitHub Pages 背誦練習

這是一個純 HTML、CSS、JavaScript 的靜態網站，不需要伺服器、資料庫或安裝套件。

## 發佈到 GitHub Pages

1. 建立一個 GitHub repository。
2. 將 `index.html`、`style.css`、`app.js` 上傳到 repository 根目錄。
3. 開啟 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. 選擇 `main` 分支及 `/(root)`，按 **Save**。
6. 等待 GitHub Pages 部署完成，網站網址通常是 `https://你的帳號.github.io/倉庫名稱/`。

## 功能

- 全部 250 句、1,000 字，依原文順序排列。
- 整句填空：輸入四字後核對。
- 提示式填字：隔字顯示提示。
- 顯示答案、上一句、下一句、隨機抽句。
- 可展開查看完整全文。
- 手機與桌面版自適應。

## 文字版本

採傳統漢字通行文本。古籍傳本及現代整理本在少數字形上可能存在異文；如需指定某一底本，可替換 `app.js` 開頭的 `phrases` 陣列。
