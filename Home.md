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

#### iTunes Music Library.xmlへのパス

iTunes Music Library.xmlへのパス（Mac OS Xでは（"/Users/(username)/Music/iTunes/iTunes Music Library.xml"）を設定してください。アドオンは、ここで設定したxmlファイルを解析して変換処理を行います。

#### ファイルパスを変換する

Kodiのプレイリストファイル（m3uファイル）に出力するコンテンツのファイルパスの形式が、iTunes Music Library.xmlに記述されているファイルパスの形式と異なる場合（ファイルパスの文字列を一部他の文字列と置換する必要がある場合）は、これをチェックしてください。

#### 変換前のパス、変換後のパス

置換すべき文字列の部分と、これを置換する文字列をそれぞれ設定してください。

私の環境では、以下の設定で変換ができていますが、OSやiTunesのバージョン、利用環境で差異があるかもしれないので注意してください。

Windows 7：変換前のパス="file://localhost/"、変換後のパス=""

macOS：変換前のパス="file://"、変換後のパス=""


***

### eSpeak

![アドオン設定画面（HTML変換設定）](wiki/img/settings_espeak.png)

#### プレイリストをHTMLに変換する

HTMLファイルを生成する場合は、これをチェックしてください。

#### HTMLプレイリストのディレクトリへのパス

生成されたHTMLファイルを書き込むルートディレクトリを設定してください。

***

### OpenJTalk

![アドオン設定画面（変換実行）](wiki/img/settings_openjtalk.png)

#### 実行

一般設定、HTML変換設定にしたがって変換を開始します。変換はバックグラウンドで実行され、実行が完了すると画面に通知されます。処理対象が大量にある場合は、変換に数分かかることがあります。

***

### その他

![アドオン設定画面（変換実行）](wiki/img/settings_others.png)
