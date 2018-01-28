## Kodiアドオン：音声合成ソフトウェアラッパー

音声合成ソフトウェアラッパーは、日本語音声合成ソフトウェア[OpenJTalk](http://open-jtalk.sourceforge.net)、および英仏独ほかの多国語音声合成ソフトウェア[eSpeak](http://espeak.sourceforge.net)を、他のKodiアドオンから利用するためのミドルウェアです。

事前に[OpenJTalk](http://open-jtalk.sourceforge.net)、[eSpeak](http://espeak.sourceforge.net)をインストールしてください。
macOSでは、それぞれ、
<pre>
brew install espeak
</pre>
<pre>
brew install open-jtalk
</pre>
でインストールできます。
インストール後、アドオン設定画面で各音声合成ソフトウェアの実行ファイルのパスを設定してください。

アドオン設定画面では、以下にしたがって設定してください。

***

### 一般設定

![アドオン設定画面（一般設定）](wiki/img/settings_general.png)

#### 言語

アドオンは、ここで設定したxmlファイルを解析して変換処理を行います。

#### 音量

これをチェックしてください。

#### 速度

置換すべき文字列の部分と、これを置換する文字列をそれぞれ設定してください。

***

### eSpeak

![アドオン設定画面（HTML変換設定）](wiki/img/settings_espeak.png)

#### 実行ファイル

eSpeakの実行ファイル _eSpeak_ のパスを指定してください。

#### ボイス

eSpeakの-vオプションで指定するvariantを選択してください。
男声の +m1 +m2 +m3 +m4 +m5 +m6 +m7 および女声の +f1 +f2 +f3 +f4 が用意されています。
autoを指定するとvariantの指定はなされません。

***

### OpenJTalk

![アドオン設定画面（変換実行）](wiki/img/settings_openjtalk.png)

#### 実行ファイル

OpenJTalkの実行ファイル _open_jtalk_ のパスを指定してください。

#### 辞書

OpenJTalkで使用する辞書を格納したディレクトリを指定してください。

#### ボイス

OpenJTalkで使用するボイスファイルを指定してください。

***

### その他

![アドオン設定画面（変換実行）](wiki/img/settings_others.png)

#### テスト文字列

音声合成させたい文字列を指定してください。

#### テスト

これをクリックすると「テスト文字列」で指定した文字列を、アドオン設定にしたがって音声合成します。
