# lazulworks-site

Lazul Works の作者ページ兼サポートページ（https://lazulworks.com）です。
素の HTML と CSS だけでできた静的サイトで、ビルドや外部ライブラリは使っていません。

```
index.html               トップ（紹介・アプリ一覧・お問い合わせ）
style.css                共通スタイル（ダークモード対応）
site.js                  表示アニメーション
fonts/                   Jost（Futura が無い端末向けの代わりの書体、SIL OFL）
adveil/index.html        Adveil サポート
adveil/privacy.html      Adveil プライバシーポリシー
matte-home/index.html    Matte Home サポート
matte-home/privacy.html  Matte Home プライバシーポリシー
CNAME                    独自ドメイン（GitHub Pages 用）
```

## 公開前に残っていること

- **【要確認】の印**：確認が済んだら `<span class="check">…</span>` を消してください。`grep -rn 'class="check"' .` で一覧できます。
- **アイコン**：今は CSS で描いた仮の図形です。
- **アプリ名**：「Matte Home」は仮の名前です。

## GitHub Pages での公開

1. Settings → Pages で、Source を「Deploy from a branch」、Branch を `main` の `/ (root)` にして保存します。
2. Custom domain に `lazulworks.com` が入っていることを確かめ、DNS を GitHub Pages に向けます。
3. 設定が通ったら「Enforce HTTPS」をオンにします。

App Store Connect に登録する URL：

- サポート：`https://lazulworks.com/adveil/`、`https://lazulworks.com/matte-home/`
- プライバシーポリシー：`https://lazulworks.com/adveil/privacy.html`、`https://lazulworks.com/matte-home/privacy.html`
