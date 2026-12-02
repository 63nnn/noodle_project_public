# 研究介紹網站

網站來源為 `web/`，純 HTML/CSS，沒有 npm 安裝或 build 步驟。GitHub Actions 只將此目錄部署至 Pages，不將其他專案檔案放入 Pages artifact；公開 repository 的其他檔案仍可透過 GitHub 閱讀。

## 第一次上線

1. 將 `web/`、`.github/workflows/pages.yml` 與本說明提交並 push 到 `main`。
2. GitHub repository → Settings → Pages → Build and deployment → Source 選 **GitHub Actions**。不用建立另一份 workflow，也不使用 Deploy from a branch。
3. 若先 push 再開啟 Pages，第一次執行可能失敗。完成設定後，到 Actions → Deploy research website → Run workflow，選 main 執行即可。
4. 等待 workflow 成功，於 Settings → Pages → Visit site 開啟網址。一般網址為 `https://<帳號>.github.io/<repo名稱>/`。
5. 確認桌面與手機呈現、所有頁內跳轉，以及官方議程連結；將正式網站網址加入備審冊末。

之後 push 到 main 且變更 web 或此 workflow，會自動更新網站。本次未代為 commit、push、設定遠端或發布。

## 更新內容

- `web/index.html`：研究文字、數值與來源連結。
- `web/assets/style.css`：版面與響應式樣式。
- `web/files/`：之後可放已確認可公開的簡報 PDF。放入此目錄會隨部署公開，即使首頁沒有連結也一樣。
- 全文與簡報尚未加入；確認作者及出版授權後，才複製公開版 PDF 並在發表區加入相對連結，例如 `files/icim2025-slides.pdf`。不要連到本機磁碟路徑。

本機可直接開啟 index.html；或在 repo 執行 `python -m http.server 8000 --directory web` 後開啟 http://localhost:8000。停止預覽使用 Ctrl+C。

## 內容依據與界線

- 依 ICIM 2025 論文作者稿整理；正式題名採內文 Factory Digital Twins。
- 方法：論文第 5–8 頁。B round 是改寫原問題，不描述成獨立未知領域測試。
- 比較表：第 11 頁 Table 9，摘錄 Gemini Type 3、GPT 50 epochs、Taiwan-LLM 200E128B。不是完整模型排行；不同模型資料形式與適配方法不同。
- 人工評估：第 12–13 頁，75 位參與者、13 題。未使用「顯著優於」等未附統計檢定的敘述。
- 個人貢獻依本人提供的申請素材；不把團隊平台都歸為個人完成。
- 官方來源：https://icim2025c.gm.ntpu.edu.tw/program 。場次 IS/ISS3、論文編號 151；Google Drive 閱讀器不保證支援頁面定位，頁面提供查找提示。
- 首頁無全文或簡報下載假按鈕，沒有虛構獎項、DOI、出版社出版狀態或線上互動 Demo。

尚未在 GitHub 實際部署；遠端 Actions 與 Pages 權限須以第一次執行結果為準。
