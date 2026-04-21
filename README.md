# NextLift AI 🏋️ — 完全静的版

> サーバー不要。Vercel不要。HTMLファイル1つで全世界に公開。

## ファイル構成

```
nextlift-ai/
├── index.html     ← アプリ本体（これだけあれば動く）
├── manifest.json  ← PWA設定
├── sw.js          ← Service Worker（オフライン対応）
├── icon-192.png   ← PWAアイコン
└── icon-512.png   ← PWAアイコン
```

---

## 🌍 全世界に無料公開する方法

### 方法①: GitHub Pages（最も簡単・永続無料）

```bash
# 1. GitHubリポジトリ作成（github.comでNew Repository）
git init
git add .
git commit -m "NextLift AI v2"
git remote add origin https://github.com/あなたのID/nextlift-ai.git
git push -u origin main
```

**2.** GitHubリポジトリ → Settings → Pages  
**3.** Source: `main` ブランチ → Save  
**4.** `https://あなたのID.github.io/nextlift-ai` で公開完了 🎉

---

### 方法②: Cloudflare Pages（無料・爆速CDN）

1. [pages.cloudflare.com](https://pages.cloudflare.com) にログイン
2. "Create a project" → "Direct Upload"
3. このフォルダをドラッグ&ドロップ
4. `https://nextlift-ai.pages.dev` で即公開

---

### 方法③: ローカルネットワーク（同じWi-Fi内）

```bash
# Python がある場合
python3 -m http.server 8080

# Node.js がある場合
npx serve .
```

→ `http://PCのIPアドレス:8080` でスマホからアクセス可能

---

## 🤖 OpenAI APIキーの設定

アプリの「設定」タブから直接入力できます。  
キーはこのデバイスのLocalStorageに保存され、サーバーには送信されません。  
（APIはブラウザから openai.com に直接リクエストします）

---

## 📱 スマホでPWAとして使う

### iPhone
1. **Safariで** 公開URLを開く
2. 共有ボタン → **「ホーム画面に追加」**
3. フルスクリーンアプリとして起動

### Android
1. ChromeでURLを開く
2. メニュー → **「ホーム画面に追加」**

