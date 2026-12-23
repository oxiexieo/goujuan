# 狗卷 PWA

狗卷陪你打卡、餵飯糰、晚安提醒的手機 app（PWA），放在 GitHub Pages 上用。

## 放上 GitHub Pages

1. 到 github.com 註冊／登入，右上「+」→ New repository，名字例如 `goujuan`，選 Public，建立。
2. 在 repo 頁面點「uploading an existing file」，把這個資料夾裡的檔案全部拖進去（index.html、manifest.webmanifest、sw.js、day.webp、night.webp、icon-192.png、icon-512.png、icon-maskable-512.png、apple-touch-icon.png），按 Commit changes。
3. repo 的 Settings → 左邊 Pages → Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等 1–2 分鐘，Pages 頁面會出現網址，長得像 `https://你的帳號.github.io/goujuan/`。

## 裝到手機

- Android：Chrome 打開網址 → 右上 ⋯ →「加到主畫面」或「安裝應用程式」。
- iPhone：Safari 打開網址 → 分享 →「加入主畫面」。

## 存檔

打卡和好感度存在手機瀏覽器裡。換手機前到 app 的「設定」頁產生存檔碼，新手機打開同一個網址後貼上匯入即可。

## 更新版本

之後要改版，把新檔案重新上傳覆蓋同名檔案即可；手機上關掉 app 重開就會更新（service worker 快取版本在 sw.js 的 CACHE 名稱，改版時記得一起改）。
