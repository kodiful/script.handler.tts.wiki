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