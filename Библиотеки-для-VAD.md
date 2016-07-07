# Обработка звука, извлечение признаков
1. [ LibXtract](http://jamiebullock.github.io/LibXtract/documentation/index.html)


# Voice activity detection
## 1. [speex](http://www.speex.org/)

Предназначена для сжатия звука.

Speech probability of presence for the entire frame is based on the average filterbank a priori SNR. 

([Статья](http://www.cmap.polytechnique.fr/~bacry/MVA/Cappe.pdf))

Перешла на кодек opus, т.к. он лучше по всем параметрам.

## 2. [Opus codec](https://github.com/gcp/opus/blob/master/silk/VAD.c)

## 3. [WebRTC VAD | реализация от Google (вроде как)](https://github.com/wiseman/py-webrtcvad/tree/master/cbits/webrtc/common_audio)
Алгоритм:
Используются фреймы 10 или 20 или 30 мс. Каждый фрейм разбивается на диапазоны: 80 Hz - 250 Hz, 250 Hz - 500 Hz, 500 Hz - 1000 Hz, 1000 Hz - 2000 Hz, 2000 Hz - 3000 Hz, 3000 Hz - 4000 Hz. Для каждого диапазона считается энергия и общая энергия фрейма в дБ. Если общая энергия не мала, то для каждого диапазона применяется Gaussian mixture models (в предположении, что есть два класса - шум и голос) и находится значение log_likelihood_ratio того, что данный диапазон голос. Все log_likelihood_ratio складываются с весами (значение весов обновляются после каждой итерации) и принимается решение по трешхолду.


1. [Bavieca](http://www.bavieca.org/index.html)
2. [bob.spear](https://pypi.python.org/pypi/bob.spear/1.1.2)
3. [MARF (обработка звука)](http://marf.sourceforge.net/)
4. [aubio](http://aubio.org/)
6. [FreeSWITCH](http://wiki.freeswitch.org/wiki/VAD_and_CNG)
7. [VoiceBox-Matlab (vadsohn)](http://www.ee.ic.ac.uk/hp/staff/dmb/voicebox/doc/voicebox/vadsohn.html)
8. [Shout](http://shout-toolkit.sourceforge.net/programmers_manual.html)
9. [LIUM](http://lium3.univ-lemans.fr/diarization/doku.php/overview)
10. [pyAudioAnalysis](https://github.com/tyiannak/pyAudioAnalysis)
11. [CMU Sphinx](http://cmusphinx.sourceforge.net/)
12. [baidu voice recognition](https://github.com/shiweixingcn/vad)
13. [Minimum Mean-squared Error A Posteriori Estimation of High Variance Vehicular Noise](https://github.com/mwv/vad)
14. [Schnitt](https://github.com/kinokocchi/Schnitt)