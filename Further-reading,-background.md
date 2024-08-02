Here are some tips good sources!

# General
### Swap space
Having issues with your machine crashing? Consider increasing the swap space: [Increase swap space](https://askubuntu.com/questions/178712/how-to-increase-swap-space).

### Wifi + ethernet = :heart:
Want to be able to google while running with arrays or udpreplay? Check [mysteriousmonkey29](https://ubuntuforums.org/showthread.php?t=2452472).


# Audio
#### PA
[Port Audio documentation](https://files.portaudio.com/docs/v19-doxydocs/index.html)

#### daemon.conf
Tips about configuring daemon.conf: [endeavouros.com](https://forum.endeavouros.com/t/stupid-simple-tweak-to-improve-pulseaudio-audio-quality/9654), [overclock.net](https://www.overclock.net/threads/how-to-get-the-best-sound-with-and-properly-configure-pulseaudio.1773073/)

#### Runtime errors
Errors when running such as:
```c
connect(2) call to /dev/shm/jack-1000/default/jack_0 failed (err=No such file or directory)
attempt to connect to server failed
connect(2) call to /dev/shm/jack-1000/default/jack_0 failed (err=No such file or directory)
attempt to connect to server failed
ALSA lib pcm_oss.c:397:(_snd_pcm_oss_open) Cannot open device /dev/dsp
ALSA lib pcm_oss.c:397:(_snd_pcm_oss_open) Cannot open device /dev/dsp
ALSA lib confmisc.c:160:(snd_config_get_card) Invalid field card
ALSA lib pcm_usb_stream.c:482:(_snd_pcm_usb_stream_open) Invalid card 'card'
ALSA lib confmisc.c:160:(snd_config_get_card) Invalid field card
ALSA lib pcm_usb_stream.c:482:(_snd_pcm_usb_stream_open) Invalid card 'card'
ALSA lib pcm_dmix.c:1005:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1005:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1032:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1005:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1005:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1032:(snd_pcm_dmix_open) unable to open slave
Expression 'GetExactSampleRate( hwParams, &defaultSr )' failed in 'src/hostapi/alsa/pa_linux_alsa.c', line: 895
connect(2) call to /dev/shm/jack-1000/default/jack_0 failed (err=No such file or directory)
attempt to connect to server failed
```
Is normal and does not disturb the performance. It mostly concerns devices not in use for this project and can be configured away if wanted.