# Slackbot(for-ni-to)  <img src="https://github.com/akihanari/Slackbot/blob/master/image/icon.png" alt="icon image" title="icon.png" width="32" height="32"> Wiki

これはあなたの日常を癒してくれる、メイド型Slackbot、for-ni-to(ふぉにと)です。

<img src="https://github.com/akihanari/Slackbot/blob/images/top.png" alt="top image" title="top.png" width="489" height="219">

## 主な機能

+ Qiita記事検索
+ 天気予報
+ 電車遅延情報
+ カレンダー表示
+ 雑談

## デモ

<img src="https://github.com/akihanari/Slackbot/blob/images/demo.gif" alt="demo image" title="demo.gif" width="480" height="320">

## 使い方（コマンド）

| コマンド | 説明 | 例 |
| :--- | :--- | :--- |
| help! | ヘルプを表示します | help! |
| qiita! 検索ワード | Qiitaの記事を検索(5件のみ表示)します | qiita! Python |
| weather! 都道府県 都市 | 天気予報を表示します | weather! 神奈川 横浜 |
| delay! 路線 | 電車の遅延情報を表示します | delay! 山手線 |
| calendar! 年 月 | カレンダーを表示します | calendar! 2020 3 |

+ ※チャンネル内ではメンションを付けてください。（例： @for-ni-to weather! 東京 東京） ダイレクトメッセージ内では不要です。
+ ```weather!``` など単体でコマンドを実行した場合は補助機能があります
+ その他雑談ができます

## 動作環境

+ Python-3.7.0
  + ライブラリ
    + pya3rt==1.1
    + slackbot==0.5.6

 ## 使用API

 + SlackAPI
 →Setup参照
 + [Livedoor お天気Webサービス](http://weather.livedoor.com/weather_hacks/webservice)
 + [鉄道遅延情報のjson](https://rti-giken.jp/fhc/api/train_tetsudo/)
 + [recruit-tech TalkAPI](https://a3rt.recruit-tech.co.jp/product/talkAPI/)
 →Setup参照


## Setup
1. リポジトリをフォーク&クローン
2. ボットインテグレーションを追加、Slack APIを取得
3. Talk APIを取得
4. Python,必要なライブラリのインストール
5. A.ローカル環境で動かす場合（PC起動時のみ動作）
   + 環境変数を設定

   B.Herokuで常時稼働させる場合
   + Herokuでアプリの作成
   + HerokuにGitHubのリポジトリを連携
   + Herokuに環境変数を設定
6. 完成！


### 1.リポジトリをフォーク & クローン
 + このリポジトリをフォーク、クローンします。
(※Herokuで常時稼働させる場合はクローン不要)

```
$ git clone https://github.com/akihanari/Slackbot
$ cd Slackbot
```

### 2.ボットインテグレーションの追加 & Slack APIトークンの発行
 + [こちらのURL](https://my.slack.com/services/new/bot)にサインインします。
 + ボットのユーザー名（for-ni-to）を追加し、「ボットインテグレーションを追加する」をクリックします。
<img src="https://github.com/akihanari/Slackbot/blob/images/setup_01.png" alt="setup_01 image" title="setup_01.png" width="50%" height="50%">

 + APIトークンが発行されます(赤い四角の部分)。これをメモしておきます。
<img src="https://github.com/akihanari/Slackbot/blob/images/setup_02.png" alt="setup_02 image" title="setup_02.png" width="50%" height="50%">

 + botのアイコン画像を設定します(アイコン用の画像は/icon フォルダに格納されています)。
<img src="https://github.com/akihanari/Slackbot/blob/images/setup_03.png" alt="setup_03 image" title="setup_03.png" width="50%" height="50%">

 + 上記の設定を終えたら、「インテグレーションの保存」をクリックして保存します。
<img src="https://github.com/akihanari/Slackbot/blob/images/setup_04.png" alt="setup_04 image" title="setup_04.png" width="50%" height="50%">

 + Slackにbotの動作確認用のチャンネルを追加、チャンネル左上の人型のマークを押し、App→「アプリを追加する」からbotを追加します。
<img src="https://github.com/akihanari/Slackbot/blob/images/setup_05.png" alt="setup_05 image" title="setup_05.png" width="50%" height="50%">

 + ひとまずSlack側の設定は完了です。

### 3.Talk API KEYの発行
 + [recruit-tech TalkAPI](https://a3rt.recruit-tech.co.jp/product/talkAPI/)にアクセスし、「API KEY発行」をクリックします。メールアドレスを入力すると、API KEYが発行されます。

<img src="https://github.com/akihanari/Slackbot/blob/images/talkapi.png" alt="talkAPI image" title="talkapi.png" width="50%" height="50%">

### 4. （※ローカル環境で動かす場合）Python,必要なライブラリのインストール
 + Python3.7.0の仮想環境を作成します。
 + 必要なライブラリをインストールします。
```
$pip install pya3rt==1.1
$pip install slackbot==0.5.6
```

### 5-A. ローカル環境で動かす場合（PC起動時のみ動作）
 + 環境変数を設定
　PCに環境変数を設定します(下記参照)。
```
$export SLACKBOT_API_TOKEN='SlackAPIキー'
$export TALK_API_KEY='TalkAPIキー'
```
 + 起動コマンド
  cloneしたフォルダへ移動し、以下のコマンドを実行します。
```
$python run.py
```

### 5-B. Herokuで常時稼働させる場合
 + Herokuの会員登録
   + [Herokuの公式サイト](https://jp.heroku.com/)にアクセスし、「無料で会員登録」をクリックします。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_06.png" alt="setup_06 image" title="setup_06.png" width="50%" height="50%">

   + 必要事項が記入できたら、「無料アカウント作成」をクリックします。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_07.png" alt="setup_07 image" title="setup_07.png" width="50%" height="50%">
     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_08.png" alt="setup_08 image" title="setup_08.png" width="50%" height="50%">

 + アプリの作成
   + 画面右上の「New」→「Create new app」をクリックします。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_09.png" alt="setup_09 image" title="setup_09.png" width="50%" height="50%">

   + 「Appname」を入力します。このAppnameは一意みたいなので、好きな名前を付けてください。入力できたら、「Create app」をクリックします。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_10.png" alt="setup_10 image" title="setup_10.png" width="50%" height="50%">

 + Settings
   + Confing Varsの「Add」で、メモしておいたAPIキーを設定します  
（※**key**には下記のkey名、**value**にはそれぞれ取得したAPIキーを設定してください）。
   + Buildpacksの「Add buildpack」でPythonを選択します。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_11.png" alt="setup_11 image" title="setup_11.png" width="50%" height="50%">
     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_12.png" alt="setup_12 image" title="setup_12.png" width="50%" height="50%">

    | key | value |
    | :--- | :--- |
    | SLACKBOT_API_TOKEN | SlackAPIキー |
    | TALK_API_KEY | TalkAPIキー |


 + Deploy
   + 中央の「GitHub」をクリックします。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_13.png" alt="setup_13 image" title="setup_13.png" width="50%" height="50%">

   + GitHubの連携をします。（参考：[heroku 初級編 - GitHub から deploy してみよう -](https://qiita.com/sho7650/items/ebd87c5dc2c4c7abb8f0)）
     「Connect to GitHub」をクリックして、GitHubアカウントを認証・連携します。

   + 連携ができたら、「Search for a repository to connect to」の下のボックスに「Slackbot」を入力、「Search」をクリックします。下にフォークしてきたリポジトリが表示されたら、右の「Connect」をクリックします。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_14.png" alt="setup_14 image" title="setup_14.png" width="50%" height="50%">

   + 無事Connectできたら、「Manual deploy」のbranchが「master」になっていることを確認し、「Deploy Branch」をクリックします。

     <img src="https://github.com/akihanari/Slackbot/blob/images/setup_15.png" alt="setup_15 image" title="setup_15.png" width="50%" height="50%">

### 6. 完成です！ for-ni-toちゃんに色々話しかけてみてくださいね！
<img src="https://github.com/akihanari/Slackbot/blob/images/top.png" alt="top image" title="top.png" width="489" height="219">

## 作者
akihanari

Twitter: [@akihanari](https://twitter.com/akihanari)  
mail to: akihanari@mail.com

## ライセンス
This software is released under the MIT License.

※アイコン画像はSlackのアイコン画像としてのみお使いください。

# References

Slackbot:
+ [ビットログ](https://blog.bitmeister.jp/?p=3892)

API:
+ [Slackbot備忘録(1)](https://qiita.com/usomaru/items/529b6f40902ee1eda125)
+ [リクルートのTalk APIを用いてslack bot(python製)に会話機能を追加する](https://qiita.com/takahirono7/items/197375db24a03cbcd591)

Heroku:
+ [pythonで作ったSlackBotを常駐化するまでの備忘録](https://qiita.com/usomaru/items/6eed064690cdb7988e54)
+ [heroku 初級編 - GitHub から deploy してみよう -](https://qiita.com/sho7650/items/ebd87c5dc2c4c7abb8f0)

## URL
[GitHub](https://github.com/akihanari/Slackbot)
