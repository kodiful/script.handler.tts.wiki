## Kodiアドオン：音声合成ソフトウェアラッパー

音声合成ソフトウェアラッパーは、日本語音声合成ソフトウェア[OpenJTalk](http://open-jtalk.sourceforge.net)や、英仏独ほかの多国語音声合成ソフトウェア[eSpeak](http://espeak.sourceforge.net)を、他のKodiアドオンから利用するためのミドルウェアです。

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

iTunes Music Library.xmlへのパス（Mac OS Xでは（"/Users/(username)/Music/iTunes/iTunes Music Library.xml"）を設定してください。アドオンは、ここで設定したxmlファイルを解析して変換処理を行います。

#### 音量

Kodiのプレイリストファイル（m3uファイル）に出力するコンテンツのファイルパスの形式が、iTunes Music Library.xmlに記述されているファイルパスの形式と異なる場合（ファイルパスの文字列を一部他の文字列と置換する必要がある場合）は、これをチェックしてください。

#### 速度

置換すべき文字列の部分と、これを置換する文字列をそれぞれ設定してください。

***

### eSpeak

![アドオン設定画面（HTML変換設定）](wiki/img/settings_espeak.png)

#### 実行ファイル

eSpeakの実行ファイル _eSpeak_ のパスを指定してください。

#### ボイス

eSpeakの-vオプションで指定するvariantを選択してください。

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