# Описание
MFCC - представление лог мощности спектра в мел частотной области.
Описывают мощность огибающей спектра, которая (огибающая) характеризует модель речевого тракта.

## Вычисление:
0. Предварительная фильтрация.

1. Take the Fourier transform of (a windowed excerpt of) a signal.

2. Map the powers of the spectrum obtained above onto the mel scale, using triangular overlapping windows.

3. Take the logs of the powers at each of the mel frequencies.

4. Take the discrete cosine transform of the list of mel log powers, as if it were a signal.

5. The MFCCs are the amplitudes of the resulting spectrum.

## Интерпретация коэффициентов
c0 - мощность всего частотного диапазона

с1 - баланс между низко- и высокочастотными компонентами во фрейме

все остальные коэффициенты не интерпретируемы (содержат мелкие детали спектра)


# Достоинства
1. Наиболее часто используемый признак.

# Недостатки
1. Не робастен при наличии аддитивного шума (обычно нормализуют для уменьшения влияния шума).
2. Уравнивают низкие и высокие аплитуды в лог спектре.

# Источники
[Статья (рекомендуется к прочтению)](http://practicalcryptography.com/miscellaneous/machine-learning/guide-mel-frequency-cepstral-coefficients-mfccs/)

[habrahabr](https://habrahabr.ru/post/140828/)

[Статья](http://recognize-speech.com/feature-extraction/mfcc)

[wiki](https://en.wikipedia.org/wiki/Mel-frequency_cepstrum)

[github alejes](https://github.com/alejes/VAD/wiki/MFCC)

