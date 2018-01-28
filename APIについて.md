
|変数名|変数が指定する内容|変数を指定しない場合|
|:---|:---|:---|
|lang|言語（※１）<br/>自動判定する場合はautoを指定してください|アドオン設定の言語の指定にしたがいます|
|amp|音量（※２）|アドオン設定の音量の指定にしたがいます|
|speed|速度（※３）|アドオン設定の速度の指定にしたがいます|
|quiet|音声合成結果を再生しない場合（ファイル出力するだけの場合）はtrueを指定してください|音声合成結果を再生します|
|text|音声合成する文字列<br/>txt_fileが指定されている場合この指定は無視されます|アドオン設定のテスト文字列の指定にしたがいます|
|txt_file|音声合成する文字列を記述したテキストファイルの絶対パス|textの指定にしたがいます|
|wav_file|音声合成結果の出力先とするファイルの絶対パス|ファイル出力されません|

（※１）言語

|値|言語|
|:---|:---|
|auto|textまたはtxt_fileの内容から自動判定|
|Afrikaans|アフリカーンス語|
|Catalan|カタロニア語|
|Croatian|クロアチア語|
|Czech|チェコ語|
|Danish|デンマーク語|
|Dutch|オランダ語|
|English|英語|
|Finnish|フィンランド語|
|French|フランス語|
|German|ドイツ語|
|Greek|ギリシャ語|
|Hungarian|ハンガリー語|
|Italian|イタリア語|
|Japanese|日本語|
|Kannada|カンナダ語|
|Latvian|ラトビア語|
|Polish|ポーランド語|
|Portuguese|ポルトガル|
|Romanian|ルーマニア語|
|Slovak|スロバキア語|
|Spanish|スペイン語|
|Swahihi|スワヒリ語|
|Swedish|スウェーデン語|
|Tamil|タミル語|
|Turkish|トルコ語|

（※２）音量

|音声合成ソフトウェア|オプション|音声合成ソフトウェアに引き渡される値|
|:---|:---|:---|
|eSpeak|-a|amp*100|
|OpenJTalk|-g|10*log(amp)/log(10)|

（※３）速度

|音声合成ソフトウェア|オプション|音声合成ソフトウェアに引き渡される値|
|:---|:---|:---|
|eSpeak|-s|speed*175|
|OpenJTalk|-r|speed|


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