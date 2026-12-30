# Tracker / Трекер

[English](#english) · [Русский](#русский)

## English

The tracker uses the optional KR580VI53 timer circuit with amplitude control and an extra PWM output. See the [circuit diagram](../PWM53.jpg).

Copy `tracker.bin` and `dream.mus` into the current directory on the USB storage device, then run:

```text
CALL TRACKER.BIN DREAM.MUS
```

The `.MUS` file format is documented in the [main PeaceDOS README](../README.md#music-and-pwm). The additional timer circuit is required; the standard Radio-86RK board should not be assumed to provide it.

## Русский

Для воспроизведения музыки применяется схема на таймере КР580ВИ53. Такая схема реализует возможность управления амплитудой и дополнительно предоставляет один канал ШИМ:

![Синтезатор на таймере КР580ВИ53](../PWM53.jpg)

Файл содержащий музыку имеет очень простой формат. Первый байт в файле задает скорость падения амплитуды ноты $01-$3F. Последующие пары байт указыват на продолжительность звучания ноты в кадрах, и номер ноты. Всего доступно 5 октав. Нота "До" нулевой октавы имеет индекс 0. Значение $FE - пауза. Значение $FF - обязательный признак конца мелодии.

Музыкальные файлы хранятся с расширением .MUS

Пример команды запуска проигрывателя:<br>

```text
CALL TRACKER.BIN DREAM.MUS
```

Скопируйте `tracker.bin` и `dream.mus` в текущий каталог USB-накопителя. Для работы необходима дополнительная схема на КР580ВИ53, показанная выше.

[Назад к документации PeaceDOS](../README.md)
