## 工事中
<img src="https://github.com/akihanari/Slackbot/blob/images/top.png" alt="top image" title="top.png" width="489" height="219">

# Slackbot(for-ni-to)

これはあなたの日常を癒してくれる、メイド型Slackbotです。

## 主な機能

+ Qiita検索
+ 天気予報
+ 電車遅延情報
+ カレンダー表示
+ 雑談

## デモ

<img src="https://github.com/akihanari/Slackbot/blob/images/demo.gif" alt="demo image" title="demo.gif" width="480" height="320">

## コマンド

| コマンド | 説明 | 例 |
| :--- | :--- | :--- |
| help! | ヘルプを表示します | help! |
| qiita! 検索ワード | Qiitaの記事を検索(5件のみ表示)します | qiita! Python |
| weather! 都道府県 都市 | 天気予報を表示します | weather! 神奈川 横浜 |
| delay! 路線 | 電車の遅延情報を表示します | delay! 山手線 |
| calendar! 年 月 | カレンダーを表示します | calendar! 2020 3 |

+ ```weather!``` など単体でコマンドを実行した場合は補助機能があります

## 動作環境

+ Python-3.7.0
  + ライブラリ
    + certifi==2019.11.28
    + chardet==3.0.4
    + idna==2.9
    + pya3rt==1.1
    + requests==2.12.4
    + six==1.14.0
    + slackbot==0.5.6 *
    + slackclient==2.5.0
    + slacker==0.14.0 *
    + urllib3==1.25.8
    + websocket-client==0.44.0

 ## 使用API

 + SlackAPI
 →Setup参照
 + [Livedoor お天気Webサービス](http://weather.livedoor.com/weather_hacks/webservice)
 + [鉄道遅延情報のjson](https://rti-giken.jp/fhc/api/train_tetsudo/)
 + [recruit-tech TalkAPI](https://a3rt.recruit-tech.co.jp/product/talkAPI/)
 →メールアドレスを登録することでAPIキーを取得できる


## Setup
 セットアップ方法を書く。用意するハードウェアとソフトウェアをセットアップするためのコマンドを記載する

## 使い方
使い方。なるべく具体的に書く。サンプルも書く

### ローカル環境で動かす場合（PC起動時のみ動作）
1. リポジトリをクローンする。
2. [こちらのURL](https://my.slack.com/services/new/bot)にサインインして、カスタムインテグレーションを追加します。
3. Slack APIを取得します。
4. Talk APIを取得します。
<img src="https://github.com/akihanari/Slackbot/blob/images/talkapi.png" alt="talkAPI image" title="talkapi.png" width="415" height="295">

#### 2.カスタムインテグレーションの追加
1. [こちらのURL](https://my.slack.com/services/new/bot)にサインインします。
2. ボットのユーザー名（for-ni-to..._何でもいいかも？_）を追加し、「ボットインテグレーションを追加する」をクリックします。
<img src="https://github.com/akihanari/Slackbot/blob/images/setup_01.png" alt="setup_01 image" title="setup_01.png" width="415" height="249">

3. APIトークンが発行されます。
<img src="https://github.com/akihanari/Slackbot/blob/images/setup_01.png" alt="setup_01 image" title="setup_02.png" width="415" height="249">
4. 
5. 

5. PCに環境変数を設定する(下記参照)
```
$export SLACKBOT_API_TOKEN='SlackAPIキー'
$export TALK_API_KEY='TalkAPIキー'
```
6. ```$python run.py```

### Herokuで常時稼働させる場合
1. このリポジトリをフォークする。
2. [こちらのURL](https://my.slack.com/services/new/bot)にサインインして、カスタムインテグレーションを追加する。
3. Slack API Tokenを取得
4. Talk API キーを取得
5. Herokuでアプリを作成
6. Herokuに環境変数を設定
| key | value |
| :--- | :--- |
| SLACKBOT_API_TOKEN | SlackAPIキー |
| TALK_API_KEY | TalkAPIキー |
7. Deploy

## インストール

```
$ git clone https://github.com/akihanari/Slackbot
$ cd Slackbot
```

## 作者
akihanari

[@akihanari](https://twitter.com/akihanari)
mail to: akihanari@mail.com

## ライセンス
This software is released under the MIT License, see LICENSE.

※アイコン画像はSlackのアイコン画像としてのみお使いください。

# References

*参考にした情報源（サイト・論文）などの情報、リンク*

Slackbot:
+ [ビットログ](https://blog.bitmeister.jp/?p=3911)

API:
+ [Slackbot備忘録(1)](https://qiita.com/usomaru/items/529b6f40902ee1eda125)
+ [リクルートのTalk APIを用いてslack bot(python製)に会話機能を追加する](https://qiita.com/takahirono7/items/197375db24a03cbcd591)

Heroku:
+ [pythonで作ったSlackBotを常駐化するまでの備忘録](https://qiita.com/usomaru/items/6eed064690cdb7988e54)

## URL
[GitHub](https://github.com/akihanari/Slackbot)
