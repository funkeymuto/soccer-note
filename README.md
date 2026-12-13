# TRAINING NOTE（サッカーノート）

子どもが練習のあとにスマホで1日1行書く、サッカーノートのWebアプリ。
家族も同じページで読んで👍を送れる。

- アプリのURL：https://funkeymuto.github.io/soccer-note/
- 最初に開くときだけ家族の合言葉を入れる（合言葉はここには書かない）

## 置き場所（3か所）

| 役割 | 場所 | 中身 |
| --- | --- | --- |
| 画面 | GitHub：funkeymuto / soccer-note（このリポジトリ） | index.html（見た目と動き） |
| 保存係 | Google Apps Script：プロジェクト「サッカーノート」（script.google.com/home） | コード.gs（合言葉チェック・保存・読み出し・👍） |
| データ | Googleドライブ：スプレッドシート「サッカーノート」の「ノート」シート | 1行＝1日分 |

3つとも親のアカウント（GitHub は funkeymuto、Google は親のGoogleアカウント）の中にある。

## 仕組み

1. スマホで上のURLを開く → GitHub Pages から画面（index.html）が届く
2. 書いたノートと合言葉が、Apps Script のウェブアプリURLに送られる（URLは index.html の中の `API` に書いてある）
3. Apps Script が合言葉を確かめて、スプレッドシートに1行書き込む
4. ノートの一覧が画面に戻ってきて表示される

画面を GitHub に分けたのは、Google が Apps Script のページを子ども用のアカウントでは開けないようにしているため。

## 直し方

**画面を変える**：index.html を書き換えて、このリポジトリで「Add file」→「Upload files」→「Commit changes」。1〜2分で反映。

**保存のしかた・合言葉を変える**：script.google.com/home → プロジェクト「サッカーノート」→ コード.gs を直して保存 →「デプロイ」→「デプロイを管理」→ 鉛筆 →「新バージョン」→「デプロイ」。保存だけでは反映されない。URLは変わらない。

**データを直す・消す**：スプレッドシート「サッカーノート」の「ノート」シートを直接編集する。

## 用語

- GitHub：プログラムのファイルを置くネット上の倉庫（Microsoft運営）
- GitHub Pages：倉庫に置いたページをWebサイトとして公開する機能
- Apps Script：Google版のマクロ。Googleのサーバーで24時間動く
- デプロイ：書いたコードをURLから使える状態に出すこと

作成：2026年12月
