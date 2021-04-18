[folder](https://github.com/nkzmsb/howto/tree/master/log)
# Introduction
## 目的
この記事の目的は、pythonを少しかじった程度の人が、標準ライブラリとして提供されているloggingモジュールを使って「なんとなくロギングできるようになる」ことです。
最後には、なんとなくロギングするための"NotBadExample"も紹介します。   
説明には正確性や拡張性に欠く部分があるのですが、この記事の内容をおさえておけば、公式文書の[HowTo記事](https://docs.python.org/ja/3/howto/logging.html)（結構わかりやすい）も半分以上理解できると思います。
ですので、自分でいろいろと調べたり試すことで理解の精度を自分で向上させることができるようになります。   
より発展的な話はlog2という記事で提供する予定です。

## ロギング機能とは？
まず、そもそもログとは何か？という話です。ログというと「ログファイルに記録」という感じがするのですが、実際はもう少し広義の意味を持っていて、pythonの公式HPには「ソフトウェアが実行されているときに起こったイベントを追跡する」と記載があります。もう少しゆるく「プログラム内のデータを可視化すること」ととらえてもいいのかなと思います。つまり、ファイルに記録するだけではなく、画面に表示したり、メールを自動で送信することもログです。   
じゃあそのログっていつ使うの？と思うかもしれませんが、結構、当たり前に使えるものだと思います。
例えば、
```python
DEBUG = True
...
if DEBUG:
	print("the value is {}".format(val))
```
なんてコードを書いている人も少なくないのではないでしょうか。こういうコードも、プログラムのスケールとか、使い方にもよっては悪くはないでしょう。   
しかし、ここから滔々と説明するloggingに関する一般的な知識を保有しておけば、このようなコードを書くよりも、loggingを使うほうが比べ物にならないくらい便利なことが多いのです。

## ログレベル
さて、上記のコード例では、DEBUGかどうかの２つの場合分けだけでしたが、「開発中だけ画面に表示したい」だとか、「何かあった時にはココの値を見たくなるので記録しておきたい」とか、開発や保守工程の段階によってやりたいことが変わってくるのは自然な欲求だと思います。そういう場合分けのために、Pythonには、レベルが低い順から
- DEBUG
- INFO
- WARNING
- ERROR
- CRITICAL

の５段階が準備されていて、やろうと思えばオリジナルのレベルを設定することも可能です。「どのレベル以上をログするか」を指定して、その条件に満たすログを実行することが可能です。例えば、「DEBUGレベルではaとbを、INFOレベルではさらにそれらの和をファイルに記録する」というコードを書くことができて、「今は開発中なので、そのコードをDEBUGレベルでログするようしよう」だとか、「リリース段階なのでWARNINGレベル以上でログするように指定（このDEBUGやINFOレベルのログは実行されない）しよう」ということができます。HPには、「いつ使うか」も記載されているのでわかりやすいです。が、正直、WARNING以上についてはホンモノのシステムでは重要なのかもしれませんが、私が書くプログラムではこれを使い分ける必要性にはそんなに遭遇しません。逆に、DEBUGの下に例えばTRACEとか欲しいなぁ～とか思ったりもしますが、ここにバリエーションがあっても可読性が落ちるデメリットのほうが大きいのだろうと納得しています。デフォルトのログレベルはWARNINGで、ローンチの際にはWARNINGだったりINFOを設定されることが多いようです。

# 基本的なロギング
簡単な例を見てみましょう。[basic_log.py](https://github.com/nkzmsb/howto/blob/master/log/basic_log.py)を参照してください。   
やりたいことは、ダミー処理の中で、
- DEBUGモードではa,b,cすべての情報を画面に表示させたい
- INFOモードではcのみの情報を画面に表示させたい
- それ以外では特に画面表示しない

です（やりたいことが、ロギング機能に寄っていることはご愛嬌）。
最後には、画面表示ではなく、ファイル出力する方法にも触れます。   
まずはロギング機能を使わずにやると、こんな感じになるかと思います。

```python:from basic_log.py
# logレベルの設定
MODE = "INFO"
for i in range(5): # 適当な繰り返しの処理を再現
    # 適当な処理・処理時間を再現
    a = i
    b = i * 2
    c = a + b
    time.sleep(1)

    if MODE == "DEBUG" or MODE == "INFO":
        print("a:{}, b:{}".format(a,b))
    if MODE == "INFO":
        print("c:{}".format(c))
```

それでは、同じようなことをロギング機能を使うとどうなるのでしょうか。   
まず、loggingモジュールをインポートして、basicConfigのlevelでロギングレベルを設定してあげます。
ログメッセージは、各所にlogging.debugやlogging.info等でレベルをそれぞれに設定しながら記述します。

```python:from basic_log.py
import logging

# logレベルの設定
logging.basicConfig(level=logging.DEBUG
                    , filename="log/basic_log.log" # This kwarg is not necessary when displaying imfomation on the screen
                    )
for i in range(5): # 適当な繰り返しの処理を再現
    # 適当な処理・処理時間を再現
    a = i
    b = i * 2
    c = a + b
    time.sleep(1)

    # DEBUGモード時の処理
    logging.debug("a:{}, b:{}".format(a,b))

    # INFOモード時の処理
    logging.info("c:{}".format(c))
```

基本的な例なので、ありがたみを感じにくいかもしれませんが、MODEというオリジナルのグローバル変数を使う方法に比べると、より一般的で可読性の高いコードになったことは感じられるのではないでしょうか。
ちなみにこれらの情報を画面出力ではなくファイル出力するためには、basicConfigにfilenameを渡してあげれば一応は可能です。   
このくらいでもお手軽ですぐ使いこなせる武器として使えます...と言いたいところですが、余計な問題を避けたければ、もう少し辛抱して本記事の最後まで読んだほうがいいです。

# モジュール毎の設定
## Logはどこから？
基本的なロギングを学んだ次の段階として、それぞれやりたいこと（例えば「ログに時刻を含めたい」など）はあるかと思います。
が、この時点で次のようなことを考えられる人はすごいと思います。   
「どのモジュールがログしたのかどうやって分かるの？」   
少し確認してみましょう。   
[setting.py](https://github.com/nkzmsb/howto/blob/master/log/setting.py)のsetting()内のset_dic["MODE"]を"WhereFrom"に設定して、
[main.py](https://github.com/nkzmsb/howto/blob/master/log/main.py)を実行してください。   
main.pyからmodule1,2のf1,f2を呼び出して実行しているのですが、以下のようなログが発生します。   
**\>>> INFO:root:debug log!!**   
果たしてどこから発生したのでしょうか？   
もちろん、これはテストコードなので追っていけば簡単にどこがログの発生源なのかわかります。
しかし、ログ発生イベント条件がもっと複雑だったら？もっと多くのモジュールが使われていたら？？
すべてのログメッセージを同じにするなんていう愚行を働く人はいないとは思いますが...それでもログの発生源を見つけるのは難しくなりそうです。   
要するに、ログというものは"どこで発生したか？"の情報を含むことが非常に大事だということです。一つのアイデアとしては、以下のようにログのメッセージに手動でその情報を書き込むことです。
```python
logging.debug("@module2.f2() : debug log!!")
```
悪くないと思うのですが、あまりカッコいいやり方ではないですよね。   
少し鋭い方は、今のログに出てくる"root"の文字が怪しいと思うのではないでしょうか。

## Loggerクラス
少し話は変わるのですが、そもそもログの必要性ってモジュール毎に違う場合が多いです。   
例えば、先の例でmain.pyはmodule1とmodule2を呼び出していましたが、module2のデバッグをしたい場合、
module1はそのままでよくて（INFOでログしたい）、module2のみDEBUGでログしたいということになります。
さらに、ここでは扱いませんが、同じINFOレベルでも、あるモジュールでは情報を画面出力したかったり、また別のモジュールではファイル保存したかったりという場合もあるでしょう。   
そういった願いを叶えるために、loggingパッケージにはLoggerというクラスが準備されています。   
_もう少し詳しく言うと、loggignパッケージを呼び出した時点でLoggerクラスをほぼそのまま継承したRootLoggerというクラスのインスタンスが作成されて、basicConfigというのは、そのRootLoggerインスタンスの設定をいじっているわけです。_

結局、ロギングとはLoggerインスタンスを使って行うもので、Loggerインスタンスは必要に応じて自由に作ることができます。これにより用途に応じた、例えばモジュール毎のLoggerインスタンスを作ることで自由度の高いロギングが簡単に可能になるのです。   
例えるなら、プログラムというフィールドには監視員(Loggerインスタンス)達が配置されていて、各監視員には注目すべきイベントとイベント発生時のアクションが割り当てられているというわけです。誰がアクションしたかでフィールドのどの部分のログなのかがわかります。差し詰めRootLoggerは、loggerがimportされた場合に勝手に呼ばれる一人目の監視員といったとこでしょう。loggerがimportされる時点でロギングしたいのは間違いないので、監視員が勝手に呼ばれるのは親切ではありますが、その監視員になんでもかんでも押し付けると、わけわからないことになる...というのが前節の例です。   
それではLoggerクラスを用いたロギングをしてみましょう。
[use_logger_class.py](https://github.com/nkzmsb/howto/blob/master/log/use_logger_class.py)を実行してください。 

```python:use_logger_class.py
import logging

# これは現時点ではおまじない -> 解説後述予定
logging.basicConfig(level=logging.INFO)

logger=logging.getLogger('Mr_new_Logger') # Mr_new_Loggerという名前のLoggerクラスインスタンスをget
logger.setLevel(logging.DEBUG) # Mr_new_LoggerはDEBUGレベル以上をログします。
logger.info("logger info!!") # infoレベルのイベントを検知したメッセージを作成。
```

コードを見てみると、logging.getLogger('Mr_new_Logger')でMr_new_Loggerと名付けられたロガー（インスタンス名はlogger）が準備されたことがわかります。
そして彼が担当するイベントが発生したときに、   
**\>>> INFO:Mr_new_Logger:logger info!!**   
とログします。これまでの例では"root"と表示があった部分が"Mr_new_Logger"というようにロガーの名前になっていることがわかります。   
これで前節の、どこからLogが発生するのか？という問題の解決することができました。つまりLoggerに個別の名前を付けることで、どのLoggerがイベントを感知したのかがわかるので、
そのLoggerが監視しているイベントをたどれば、結果的にどこからLogが発生したのかわかるというわけです。   
追加情報として、以下の３点を補足します。
- コードを見てわかる通り、setLevelメソッドで各ロガーインスタンスごとにログレベルを設定できます。
- ここではロガー名を'Mr_new_Logger'としましたが、__name__とする（この例は次節で確認します）のが"良い習慣"とされています。私もロガー名は__name__としたほうがいいと思います。一番大きな理由はlog2で扱うのですが、そもそも１モジュール１ロガーくらいの節度を持った使い方がよくて、それであれば__name__でよいと納得していてもいいと思います。
- RootLoggerを用いていない(つもり)にもかかわらず、logging.basicConfig()を用いないとロギングされません。この謎もlog2で解決します。

## Logはここから
というわけで、先ほどのどこでログが発生したか分かりにくかったコードを改善してみましょう。   
[setting.py](https://github.com/nkzmsb/howto/blob/master/log/setting.py)のsetting()内のset_dic["MODE"]を"FromHere"に設定して、
[main.py](https://github.com/nkzmsb/howto/blob/master/log/main.py)を実行してください。   
やることは以下のように、モジュール毎にロガーを設定してあげるということです。getLoggerの引数には、pythonの"良い習慣"に倣って、__name__を設定します。
```python:molule1.py
import logging
logger=logging.getLogger(__name__) # 推奨されるloggerの作り方
logger.setLevel(logging.DEBUG) # loggerのレベルを設定
```
実行結果は、   
**\>>> INFO:module2:debug log!!**   
となり、前回まではすべてのログをRootLoggerで行っていたので"root"となっていた部分が、各モジュール毎にロガー名に__name__を設定したLoggerを用いることで、"module2"となって、ログイベントがmodule2で発生していることがわかります。


# もっと自由に
もっと自分好みにロギングする方法を紹介します。
## Loggerの構成要素
Loggerにはハンドラとフィルタという２つの基本的な情報が備わっています。
- ハンドラ：情報をどうするのか？
	- フォーマッタ：情報の形態をどうするのか？
- フィルタ：イベントのフィルタリング

ここでは、特に重要なハンドラ（それとその構成要素のフォーマッタ）のみを扱うことにします。
実際にはLoggerもHandlerも同じFiltererクラスから派生したものなので、このような理解は厳密ではないかもしれませんが、
今のところこの理解で困ったことはないです。

## ハンドラ
個人的には「ハンドラ」なんて聞くと、何か難しいことが始まるのではないかと警戒してしまうのですが、loggingにおけるハンドラというのは単純です。
種類は色々あるのですが、一例を上げると以下の通りです。
- SteamHandler
- FileHandler
- SocketHandler
- HMTPHandler
- NullHandler

要するに、ログ情報を使える形にするツールたちのことです。
Streamを扱って（handleして）画面出力するStreamHandler、Fileをhandleしてファイル出力するFileHandlerといった感じ。
監視員さん(Loggerインスタンス)に旗で合図(ファイル出力)してほしければ、旗(FileHandler)を持たせておかなければならないわけです。
一つのLoggerインスタンスに複数のことをやらせたければ、複数のハンドラを持たせることも可能です。

## フォーマッタ
「フォーマッタ」は名前の通りで、情報のフォーマットを定義するものです。「ログに時刻を含めたい」とか、そういう願いを叶えてくれます。
監視員さんの例に当てはめるのが少し難しいですが、実例を見てもらえばよく分かると思います。
_実際はフォーマッタはハンドラごとに定義される、つまりハンドラの構成要素と理解しておいたほうが実践的です。_
_なので、監視員さんに持たせた旗をどう動かすのかというルールということができるかもしれません。_
公式ドキュメントの[LogRecord属性](https://docs.python.org/ja/3/library/logging.html#logrecord-attributes)にマニュアルがありますので、そちらを参考に好みのフォーマットを作ればよいです。
例えば以下のようなフォーマット形式が設定可能です。
```python
'%(asctime)s\t%(name)-12s\t%(funcName)s\t%(levelname)-8s\t%(message)s'
```

## サンプルコード
以上のハンドラとフォーマッタを使った簡単な例(use_handl_format.py)を示します。
1. Logger（監視員）とFormatter（旗の振り方）とHandler（旗）とを作る
2. HandlerにFormatterをsetする（旗と旗の振り方を紐づける）
3. LoggerにHandlerをaddする（監視員に旗を渡す）

とても自然で簡単です。

```python:use_handl_format.py
import logging

logger=logging.getLogger(__name__)
logger.setLevel(logging.INFO)

# create formatter
formatter = logging.Formatter('%(asctime)s\t%(name)-12s\t%(funcName)s\t%(levelname)-8s\t%(message)s'
                              # , datefmt='%y%m%d_%H:%M:%S' # asftimeの形式を指定することも可能
                              )

# create console handler
handler = logging.StreamHandler()

# add formatter to ch
handler.setFormatter(formatter)

# add handler to logger
logger.addHandler(handler)

logger.info("info!!")
```

実行すると、ハンドラにStreamHandlerを指定しているので、画面に以下のようなログが出力されます。   
**\>>> 2021-03-06 11:51:19,373 __main__        <module>        INFO            info!!**

# 推奨されるコード(この時点でのベストプラクティス)
以上がloggingに関する大まかな仕組みと使い方の説明です。
最後に少し、情報を追加して"NotBadExample"とします。
## RotatingFileHandler
ファイルにログしていくときに、ログファイルが永遠に肥大化していくのは困ります。そんな時に使うのがRotatingFileHandler。  
とても優れものです。FileHandlerの設定に少し加えるだけで、自動的に古い情報を破棄してくれます。  
logging.handlersモジュールをインポートする必要がある点に注意が必要ですが、使い方はFileHandlerの設定に加えて、
ファイル１つ当たりの上限サイズを決定するmaxBytesと、古いログファイルをいくつ残すかを設定するbackupCoutの設定を行うだけです。
maxBytesの設定ですが、とりあえず1文字1byteくらいの目安で考えておけばいいと思います。私の場合はlog一つ当たり数百byteです。
backupCountの数だけファイルが次々にできていくのですが、filename=aaa.logとした場合、最新の（あるいはlogを追加中の）ファイル名にその名前が使用されます。
古いファイルは新しいものから順に、aaa.log.1, aaa.log.2, ...みたいな感じで命名されることになります。
なんか拡張子が変わってしまっているみたいで少し気持ちが悪いですが、そのあたりはご愛嬌ということで。
```python
handler = logging.handlers.RotatingFileHandler(filename="log/logfiles/mod2.log"
                                               , mode="a" # Logを追加していく
                                               , maxBytes=1000 # ファイル1つあたりの上限サイズ(byte)
                                               , backupCount=3 # 古いログファイルをいくつまで残すか
                                               )
```

## ログメッセージの書き方
イベント発生時のlogger.info()の引数に渡すログメッセージについてです。まず、当然ですが、フォーマッタで埋め込める情報はフォーマッタで入れてしまったほうがいいです。
それ以外の情報をここに記入するのですが、例えば以下のように辞書型で渡すことも可能です。keyやvalueについて簡単なルールを決めておけば、ログを解析する際にも効率が上がります。
```python
logger.info({"action" : "run"
            , "status" : "successful"
            , "x" : 2})
```

## NotBadExample
上記の内容を踏まえたロギングの例を示します。
[setting.py](https://github.com/nkzmsb/howto/blob/master/log/setting.py)のsetting()内のset_dic["MODE"]を"NotBadExample"に設定して、
[main.py](https://github.com/nkzmsb/howto/blob/master/log/main.py)を実行してください。   

# まとめ
もう少し発展した内容はlog2で扱いますが、ここまでの内容で、「なんとなくロギングできるようになる」「困ったら自分でドキュメントから情報を取得する」という段階にはなっているのではないかと思います。   
長い記事でしたが、エッセンスを簡単にまとめると
* モジュール毎にロガー名を__name__としたロガーを設定しておく（ログイベントの発生個所をわかりやすくなったり、モジュール毎に違うログレベルを設定したりが可能になる）
* ロガーごとに好みのハンドラとフォーマッタを設定できる