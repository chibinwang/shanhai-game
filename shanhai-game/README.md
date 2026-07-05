# 商海浮沉 — 亂世商戰 v2.0

純前端商業策略對弈遊戲。單一 HTML 檔案，無後端，無資料庫。

## 部署方式

### Vercel（推薦）
1. 將此資料夾推送到 GitHub repo
2. 在 Vercel 新增專案，選擇該 repo
3. Framework Preset 選 **Other**，Build Command 留空，Output Directory 設為 `.`
4. Deploy 完成，取得永久網址

### GitHub Pages
1. 推送到 GitHub repo
2. Settings → Pages → Source: Deploy from branch → main → / (root)
3. 幾分鐘後取得 `https://你的帳號.github.io/repo名稱/`

### 直接開啟
雙擊 `index.html` 即可在瀏覽器遊玩（本機模式）。

## 檔案說明
- `index.html` — 完整遊戲，無外部依賴（字型除外）
- `vercel.json` — Vercel 靜態部署設定

## 外部資源
- Google Fonts（Noto Serif TC / Noto Sans TC）— 需要網路連線載入，斷網時退回系統字型，遊戲仍可正常運作

## 角色平衡（v2.0）
| 角色 | 特色 |
|------|------|
| 🧔 老商人 | 3次行動但第3次受限（僅投資/升級），信譽上限8 |
| 👘 世家公子 | 每回合$200被動+信譽≥6時30%機率抵擋謀略 |
| 🎓 儒商才子 | 投資+30%，偶數回合免費預判市場事件 |
| 🏴‍☠️ 海商梟雄 | 每回合$150走私收入，謀略-25%，20%暴擊 |
| 👩‍💼 女強人 | 聯盟+50%，3次「斡旋談判」阻止對手謀略 |
| ⚔️ 武將商賈 | 破壞+50%，「威嚇索費」向低信譽對手收保護費 |
