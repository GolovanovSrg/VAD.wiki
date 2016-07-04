# Описание
MFCC - представление лог мощности спектра в мел частотной области.

## Вычисление:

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
1. Из-за отсутствия интерпретации реакция компонент MFCC на шумы не известна.
2. Уравнивают низкие и высокие аплитуды в логспектре, даже в слу

# Источники
[habrahabr](https://habrahabr.ru/post/140828/)
[Статья](http://recognize-speech.com/feature-extraction/mfcc)