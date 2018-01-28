<pre>
url = 'plugin://script.tts.wrapper/?lang={lang}&text={text}&quiet={quiet}&amp={amp}&speed={speed}&wav_file={wav_file}'.format(
        lang = 'auto',
        text = urllib.quote(text),
        quiet = 'true',
        amp = 1.0,
        speed = 1.0,
        wav_file = urllib.quote(WAV_FILE))
xbmc.executebuiltin('RunPlugin(%s)' % url)
</pre>

<pre>
url = 'plugin://script.tts.wrapper/?lang={lang}&text={text}&quiet={quiet}&wav_file={wav_file}'.format(
        lang = 'auto',
        quiet = 'true',
        amp = 1.0,
        speed = 1.0,
        txt_file = urllib.quote(TXT_FILE),
        wav_file = urllib.quote(WAV_FILE))
xbmc.executebuiltin('RunPlugin(%s)' % url)
</pre>
