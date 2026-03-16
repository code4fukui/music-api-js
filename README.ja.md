# music-api-js

音楽生成APIのJavaScript/Denoクライアントライブラリです。[MUSICAPI.ORG](https://sunoapi.org/)のAPIを使用して、簡単に曲を作成することができます。

## デモ
[デモサイト](http://code4fukui.github.io/music-api-js/)で実際に曲を生成することができます。

## 機能
- 歌詞の自動生成
- 曲のカスタマイズ生成(タイトル、スタイル、ネガティブタグ等)
- 曲の自動生成(プロンプトのみ)
- 楽曲のダウンロード

## 必要環境
- [Deno](https://deno.com/)

## 使い方
APIKEYと自分のコールバックURLを設定してください。
```
APIKEY=nnnn
CALLBACKBASE=https://xxxx.xxxx.xxxx
```

Denoで起動します:
```sh
deno serve -A --port=7001 --host="[::]" server.js
```

## ライセンス
MIT License

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
