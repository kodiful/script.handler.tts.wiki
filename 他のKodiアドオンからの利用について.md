
|変数名|変数が指定する内容|変数を指定しない場合|
|:---|:---|:---|
|lang|自動判定する場合はautoを指定してください<br/>言語を指定する場合は（※１）から指定してください|アドオン設定の言語の指定にしたがいます|
|amp|発話音量（標準1.0）|アドオン設定の音量の指定にしたがいます|
|speed|発話速度（標準1.0）|アドオン設定の速度の指定にしたがいます|
|quiet|音声合成結果を再生しない場合（ファイル出力するだけの場合）はtrueを指定してください|音声合成結果を再生します|
|text|音声合成する文字列<br/>txt_fileが指定されている場合この指定は無視されます|アドオン設定のテスト文字列の指定にしたがいます|
|txt_file|音声合成する文字列を記述したテキストファイルの絶対パス|textの指定にしたがいます|
|wav_file|音声合成結果の出力先とするファイルの絶対パス|ファイル出力されません|

（※１）指定できる言語

* Afrikaans
* Catalan
* Croatian
* Czech
* Danish
* Dutch
* English
* Finnish
* French
* German
* Greek
* Hungarian
* Italian
* Japanese
* Kannada
* Latvian
* Polish
* Portuguese
* Romanian
* Slovak
* Spanish
* Swahihi
* Swedish
* Tamil
* Turkish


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