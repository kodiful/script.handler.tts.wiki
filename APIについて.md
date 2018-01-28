xbmc.executebuiltinのRunPluginインタフェースを用いて、音声合成ソフトウェアラッパー（script.tts.wrapper）を起動します。
以下は“hello”を音声合成して発話する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.tts.wrapper/?text=hello)')
</pre>

音声合成ソフトウェアラッパー（script.tts.wrapper）は以下の引数をサポートしています。

|引数名|引数が指定する内容|引数を指定しない場合|
|:---|:---|:---|
|lang|言語（※１）|アドオン設定の言語の指定にしたがいます|
|amp|音量（※２）|アドオン設定の音量の指定にしたがいます|
|speed|速度（※３）|アドオン設定の速度の指定にしたがいます|
|quiet|音声合成結果を再生しない場合（ファイル出力するだけの場合）はtrueを指定してください|音声合成結果を再生します|
|text|音声合成する文字列<br/>txt_fileが指定されている場合この指定は無視されます|アドオン設定のテスト文字列の指定にしたがいます|
|txt_file|音声合成する文字列を記述したテキストファイルの絶対パス|textの指定にしたがいます|
|wav_file|音声合成結果の出力先とするファイルの絶対パス|ファイル出力されません|

#### （※１）言語

各国語に対して以下の値を指定してください。
自動判定する場合はautoを指定してください。

|言語|値|備考|
|:---|:---|:---|
|自動判定|auto|textまたはtxt_fileの内容から自動判定|
|アフリカーンス語|Afrikaans||
|イタリア語|Italian||
|オランダ語|Dutch||
|カタロニア語|Catalan||
|カンナダ語|Kannada||
|ギリシャ語|Greek||
|クロアチア語|Croatian||
|スウェーデン語|Swedish||
|スペイン語|Spanish||
|スロバキア語|Slovak||
|スワヒリ語|Swahihi||
|タミル語|Tamil||
|チェコ語|Czech||
|デンマーク語|Danish||
|ドイツ語|German||
|トルコ語|Turkish||
|ハンガリー語|Hungarian||
|フィンランド語|Finnish||
|フランス語|French||
|ポーランド語|Polish||
|ポルトガル|Portuguese||
|ラトビア語|Latvian||
|ルーマニア語|Romanian||
|英語|English||
|日本語|Japanese||

#### （※２）音量

指定した値（amp）は以下のように変換され、各音声合成ソフトウェアのオプションとして引き渡されます。

|音声合成ソフトウェア|オプション|引き渡される値|
|:---|:---|:---|
|eSpeak|-a|amp*100|
|OpenJTalk|-g|10*log(amp)/log(10)|

#### （※３）速度

指定した値（speed）は以下のように変換、各音声合成ソフトウェアのオプションとして引き渡されます。

|音声合成ソフトウェア|オプション|引き渡される値|
|:---|:---|:---|
|eSpeak|-s|speed*175|
|OpenJTalk|-r|speed|

***

### 設定例

<pre>
url = 'plugin://script.tts.wrapper/?lang={lang}&text={text}&quiet={quiet}&wav_file={wav_file}'.format(
        lang = 'auto',
        text = urllib.quote(text),
        quiet = 'true',
        wav_file = urllib.quote(WAV_FILE))
xbmc.executebuiltin('RunPlugin(%s)' % url)
</pre>

<pre>
url = 'plugin://script.tts.wrapper/?lang={lang}&quiet={quiet}&txt_file={txt_file}&wav_file={wav_file}'.format(
        lang = 'auto',
        quiet = 'true',
        txt_file = urllib.quote(TXT_FILE),
        wav_file = urllib.quote(WAV_FILE))
xbmc.executebuiltin('RunPlugin(%s)' % url)
</pre>