# Haruki.ai

6歳のハルキが作ったゲームや作品を公開する、静的な作品サイトです。

- Site title: **Haruki.ai**
- Subtitle: **Games and creations made by 6-year-old Haruki.**
- 公開先: [https://xxxyutaxxx.github.io/haruki.ai/](https://xxxyutaxxx.github.io/haruki.ai/)

## 現在の作品

- [赤帽子ヒーローの大冒険](games/red-hat-hero/index.html)
- [Desert Tank Rush](games/desert-tank-rush/index.html)

## Games

### Desert Tank Rush

A desert racing game made by Haruki.

- Drive an old red tank
- Collect missiles
- Avoid rocks and cacti
- Defeat enemy tanks
- Play on PC or smartphone

Play:
https://xxxyutaxxx.github.io/haruki.ai/games/desert-tank-rush/

## GitHub Pagesで公開する方法

1. GitHubでこのリポジトリの **Settings** を開きます。
2. 左メニューから **Pages** を開きます。
3. **Build and deployment** の **Source** を `Deploy from a branch` にします。
4. **Branch** を `main`、フォルダを `/(root)` にして **Save** を押します。
5. 数分待ち、Pages画面に表示される公開URLを開きます。

以後は `main` ブランチへ変更をpushすると、自動でサイトが更新されます。

## ローカルで確認する方法

リポジトリのフォルダで次を実行します。

```sh
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開きます。終了するときはターミナルで `Ctrl+C` を押します。

## 新しい作品を追加する方法

1. `games/作品名/` フォルダを作ります。作品名には半角英数字とハイフンを使います。
2. その中に作品の入口となる `index.html` を置きます。
3. 画像や音声が必要なら同じ作品フォルダ内に置き、相対パスで読み込みます。
4. ルートの `index.html` に作品カードを追加し、リンク先を `games/作品名/` にします。
5. スマホとPCの両方で表示・操作を確認してからコミットします。

例:

```text
games/
└── new-game/
    ├── index.html
    ├── image.png
    └── sound.mp3
```

## 構成

```text
.
├── index.html
├── .nojekyll
├── README.md
└── games/
    ├── desert-tank-rush/
    │   └── index.html
    └── red-hat-hero/
        └── index.html
```

画像やキャラクターは特定の既存作品に依存せず、オリジナルのものを使用します。
