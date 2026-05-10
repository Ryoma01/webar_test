<<<<<<< HEAD
# WebAR Demo — AR.js + A-Frame

AR.js と A-Frame を使ったマーカーベース WebAR。  
GitHub Pages で完全無料でホストできます。

---

## 動作確認（まず Hiro マーカーで試す）

1. `index.html` をブラウザで開く（または GitHub Pages の URL へアクセス）
2. カメラ許可を承認
3. 下記の **Hiro マーカー** をカメラに向ける → テキストと画像が表示される

**Hiro マーカー画像 URL（印刷 or 別の画面で表示）:**  
https://raw.githubusercontent.com/AR-js-org/AR.js/master/data/images/hiro.png

---

## 自作マーカーに差し替える手順

### 1. マーカー用 `.patt` ファイルを生成

1. [AR.js Marker Training](https://jeromeetienne.github.io/AR.js/three.js/examples/marker-training/examples/generator.html) を開く
2. 使いたい画像をアップロード → **Download Marker** でダウンロード  
   → `pattern-marker.patt` という名前で `markers/` フォルダに置く
3. `index.html` の `<a-marker>` を以下に変更：

```html
<a-marker type="pattern" url="markers/pattern-marker.patt" id="marker">
```

### 2. 表示したい画像を置く

- `assets/display.png` に表示したい PNG を置く

---

## GitHub Pages へのデプロイ

```bash
git init
git add .
git commit -m "initial AR content"
git branch -M main

# GitHubでリポジトリを作成後:
git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
git push -u origin main
```

GitHubリポジトリの **Settings → Pages → Branch: main / root** を選択して Save。  
数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。

> **注意:** スマートフォンのブラウザ（Chrome/Safari）からアクセスする際は  
> **HTTPS** でないとカメラが使えません。GitHub Pages はデフォルトで HTTPS なので問題なし。

---

## ファイル構成

```
webAR/
├── index.html          ← メインコンテンツ
├── assets/
│   └── display.png     ← AR空間に表示する画像（差し替え可）
└── markers/
    └── pattern-marker.patt  ← 自作マーカー（任意）
```
=======
>>>>>>> 0455dbb4e04acfa3a1489032d4fa73c8ce84d7a9
# webar_test
