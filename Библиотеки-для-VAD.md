# Обработка звука, извлечение признаков
1. [ LibXtract](http://jamiebullock.github.io/LibXtract/documentation/index.html)


# Voice activity detection
## 1. [speex](http://www.speex.org/)

Предназначена для сжатия звука.

Speech probability of presence for the entire frame is based on the average filterbank a priori SNR. 

([Статья](http://www.cmap.polytechnique.fr/~bacry/MVA/Cappe.pdf))

Перешла на кодек opus, т.к. он лучше по всем параметрам.

### Тест
Не тестировалась.

## 2. [Opus codec](https://github.com/gcp/opus/blob/master/silk/VAD.c)
Алгоритм:

Для каждого фрейма вычисляются уровень активности голоса, [спектральный наклон](https://en.wikipedia.org/wiki/Spectral_slope) и SNR. Для этого каждый фрейм разбивается на диапазоны частот 0 - Fs/16, Fs/16 - Fs/8, Fs/8 - Fs/4, and Fs/4 - Fs/2, где Fs - частота дискретизации (8, 12, 16, 24 kHz).
Диапазон 0 - Fs/16 фильтруется фильтром (передаточная функция H(z) = 1-z^(-1) - Moving Average) для уменьшения энергии на самых низких частотах. На каждом диапазоне вычисляем энергию. На основе этой энергии вычисляем остальные характеристики: SNR - среднее значение диапазонов, уровень активности голоса - основан на SNR и средней взвешенной сумме энергий диапазонов, спектральный наклон - средняя взвешенная сумма SNR диапазонов (положительные веса для низких диапазонов, отрицательные - для высоких). Считается автокорреляция и на её основании и основании посчитанных ранее значений происходит классификация (Как именно все это считается? Не ясно.). 

### Тест
Не тестировалась. Не ясно как вытянуть файлы отвечающие за vad.

## 3. [WebRTC VAD | реализация от Google (вроде как)](https://github.com/wiseman/py-webrtcvad/tree/master/cbits/webrtc/common_audio)

[Репозеторий google | новая версия vad](https://chromium.googlesource.com/external/webrtc/+/master/webrtc/modules/audio_processing/vad/)

Алгоритм:

Используются фреймы 10 или 20 или 30 мс. Каждый фрейм разбивается на диапазоны: 80 Hz - 250 Hz, 250 Hz - 500 Hz, 500 Hz - 1000 Hz, 1000 Hz - 2000 Hz, 2000 Hz - 3000 Hz, 3000 Hz - 4000 Hz. Для каждого диапазона считается энергия и общая энергия фрейма в дБ. Если общая энергия не мала, то для каждого диапазона применяется Gaussian mixture models (в предположении, что есть два класса - шум и голос) и находится значение log_likelihood_ratio того, что данный диапазон - голос. Все log_likelihood_ratio складываются с весами (значение весов обновляются после каждой итерации) и принимается решение по трешхолду.

### Тест
Слишком зашумленную тихую речь удаляет, если установить самый жесткий режим обработки. При более легком режиме - пропускает шумы. Пропускает смех, шум вперемешку с звуком двигателя, более-менее зашумленную речь опознает.

## 4. [bob.spear](https://pypi.python.org/pypi/bob.spear/1.1.2)
Используется энергия по трешхолду или  4 Hz modulation energy.

![](https://s32.postimg.org/fijmzqqx1/image.png)

### Тест
Удаляет некоторую речь (в том числе и не сильно зашумленную), требуется подбор параметров трешхолда.

## 5. [aubio](http://aubio.org/)
Предназначена для работы с музыкой. 
Алгоритм основан на простой энергии. 
[Cсылка](http://aubio.org/manpages/latest/aubioquiet.1.html).

### Тест
Не тестировалась.

## 6. [baidu voice recognition](https://github.com/shiweixingcn/vad)
Алгоритм основан на энергии поддиапазонов и трешхолде (все как то хитро считается).

###Тест
Аналогично webrtcvad.

## 7. [VoiceBox-Matlab (vadsohn)](http://www.ee.ic.ac.uk/hp/staff/dmb/voicebox/doc/voicebox/vadsohn.html)
Алгоритм основан на статистическом подходе ([Статья](http://sci-hub.cc/10.1109/97.736233))

### Тест
Необходимо подбирать много параметров. Пропускает некоторое чистое молчание. Удаляет звук двигателя, а также часть звуков слов.   

## 8. [Shout](http://shout-toolkit.sourceforge.net/programmers_manual.html)
Есть классификация на шум, речь и не речь. 

Алгоритм основан на MFCC и их производных + ZCR + GMM ([Тезисы](http://shout-toolkit.sourceforge.net/img/thesis_Marijn_Huijbregts.pdf)).

### Тест
Не тестировалась. Требуется тренеровка модели.

## 9. [Minimum Mean-squared Error A Posteriori Estimation of High Variance Vehicular Noise](https://github.com/mwv/vad)
Реализация алгоритма из [статьи](http://www.isle.illinois.edu/sst/pubs/2007/lee07dspincars.pdf)

### Тест
Пропускает шумы (в том числе и часть чистого молчания). Нужно подбирать трешхолд. Если установить трешхолд чуть больше, то удаляет некоторые буквы.

## 10. [Bavieca](http://www.bavieca.org/tools.html#)

### Тест
Не тестировалась. Требуется акустическая модель.

## 11. [CMU Sphinx](http://cmusphinx.sourceforge.net/)
Bent Schmidt Nielsen's algorithm. Each time audio comes in, the average signal level and the background noise level are updated, using the signal level of the current audio. If the average signal level is greater than the background noise level by a certain threshold value (configurable), then the current audio is marked as speech. Otherwise, it is marked as non-speech. 

Пишут, что этот алгоритм очень прост и webrtc vad лучше.

### Тест
Не тестировалась.

## VAD есть, но не ясно где
1. [FreeSWITCH](http://wiki.freeswitch.org/wiki/VAD_and_CNG)