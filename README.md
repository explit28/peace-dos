# PeaceDOS / MIR Disk Operating System «МИР»

Original project by **Dmitry Ivanov / Дмитрий Иванов**: [Peace.DOS / МИР](https://hub.mos.ru/dni-fx/peace-dos)

Maintained for **Sergey Kiselev's [Radio-86RK](https://github.com/skiselev/radio-86rk)** by [ExPLIT](https://github.com/explit28).

[English](#english) · [Русский](#русский)

# English

## Overview

PeaceDOS is a compact disk operating system for the Intel 8080 architecture. This repository maintains PeaceDOS exclusively for Sergey Kiselev's Radio-86RK implementation. Other computers and implementations are outside the support scope of this fork.

The operating system fits into an **8 KB ROM** and provides a command interpreter and file access through a CH376 module.

Main features:

- file and directory operations through CH376;
- startup scripts and manually executed scripts;
- a text template engine;
- software I2C through the i8255 / KR580VV55 parallel interface;
- monochrome WBMP image display up to 127 × 127 pixels;
- music playback through the KR580VI53 timer;
- PWM output through the KR580VI53 timer;
- calls to OS commands from external programs;
- simple background-task support.

Prebuilt ROM images and startup files are provided for the Radio-86RK.

## Hardware and ROM installation

- [Radio-86RK by Sergey Kiselev](https://github.com/skiselev/radio-86rk): hardware specifications, schematics, memory map and board documentation.
- The CH376 adapter is designed for **board revision 1.4**. Compatibility with other revisions is not guaranteed.
- Use an 8 KiB monitor EPROM/EEPROM (e.g. 27C64 or AT28C64) configured according to the board revision and chip type. Kiselev's [Project Notes](https://github.com/skiselev/radio-86rk/blob/master/Project_Notes.md#monitor-and-font-roms) describe the JP1/JP2 configuration requirements for revision 1.4.
- PeaceDOS occupies the full read-only ROM range `$E000–$FFFF` (8 KiB). Do not write PeaceDOS to the font ROM or pad it as if it were the original 2 KiB monitor firmware.

Back up the existing monitor ROM before programming the replacement. Program the complete 8192-byte image with a suitable programmer, verify it, and install it with the computer switched off. Retain the original ROM for recovery.

## CH376 connection

Connect a CH376/CH376S module with a parallel interface to the computer's expansion bus through the adapter. The required signals are `D0–D7`, `A0`, `RD`, `WR`, `CS`, `+5V` and `GND`. The `INT` and `RST` pins are not required by PeaceDOS.

**Before applying power:** compare the exact module pinout with the adapter pinout, check module orientation and check for shorts between +5V and GND. Never connect or disconnect the adapter while the computer is powered on.

A CH376 adapter PCB, pinout, and Gerber files are available in the separate [Radio-86RK CH376 Adapter repository](https://github.com/explit28/Radio-86RK_CH376-Adapter).

## Startup and language selection

At startup, PeaceDOS checks for the CH376 module and a storage medium.

- If both are ready, the OS loads and executes `AUTOEXEC.SCP` from the root directory of the storage medium.
- If the module or storage medium is unavailable, the startup script stored in ROM is executed instead. Disk operations are unavailable in this mode.

Two startup-script variants are included:

- `AUTOEXEC.SCP.EN` — English messages;
- `AUTOEXEC.SCP.RU` — Russian messages.

Copy the preferred file to the root directory of the USB storage device and rename the copy to `AUTOEXEC.SCP`.

The [`Радио-86РК/`](Радио-86РК/) directory contains `peace.dos` and `peace.dos.en` (English ROM variant), both 8192 bytes. A separate file named `peace.dos_en` is also present; its differences from `peace.dos.en` are not documented. Do not assume that the two English-named images are interchangeable.

### Prepare the USB storage device

Prepare the root of the storage device with the following files. The first three are available in [`Радио-86РК/`](Радио-86РК/):

| File on storage | Purpose |
| --- | --- |
| `AUTOEXEC.SCP` | Selected startup script (see above) |
| `LOGO.WBM` | Startup graphic referenced by the supplied scripts (`logo.wbm`) |
| `PEACEDOS.HLP` | On-device help file (`peacedos.hlp`) |
| `SYSTEM/` | Optional directory of extensionless RK-format programs from [`SYSTEM/`](SYSTEM/) |

The `SYSTEM/` directory can be copied with its extensionless program files; the ZIP archives are not required for launching these files. Optional scripts and sample assets can be copied separately as needed. Back up the storage device before changing its contents.

After startup, use `CAT` to check storage access and `HELP` to open the on-device reference. Use `SYSINFO` to inspect system settings and `MONITOR` to return to the monitor. The supplied startup scripts display their own menu; distinguish its keys from the command-prompt shortcuts.

## Repository contents

| Path | Contents |
| --- | --- |
| [`Радио-86РК/`](Радио-86РК/) | Radio-86RK ROM images, ZIP archive, startup scripts, logo and help file |
| [`SYSTEM/`](SYSTEM/) | Extensionless RK-format programs and accompanying ZIP archives |
| [`AT28C64/`](AT28C64/) | Script for programming an AT28C64 EEPROM |
| [`I2C/`](I2C/) | Example scripts for PCF8563 and SSD1306 devices |
| [`IMAGES/`](IMAGES/) | Example WBMP images |
| [`MUSIC/`](MUSIC/) | Music files, tracker binary, tracker archive, and usage notes |
| [`PWM53.jpg`](PWM53.jpg) | KR580VI53 music synthesizer and PWM circuit |
| [`86RK_I2C.jpg`](86RK_I2C.jpg) | I2C interface circuit for an i8080-class computer |

## Development

PeaceDOS is written in Intel 8080 assembly language and is intended for use with [Pretty Intel 8080 Assembler](https://svofski.github.io/pretty-8080-assembler/).

## Command reference

### System information and memory

`CHKMEM` — test memory<br>
`SYSINFO` — display the system-settings table<br>
`JUMP XXXX` — jump unconditionally to address `XXXX`; option `L` enables compatibility mode<br>
`READ XXXX` — read one byte from memory address `XXXX` and display it<br>
`WRITE XXXX [AA BB CC ...]` — write a byte array to RAM beginning at address `XXXX`; if no data bytes are specified, the current system-variable value is written<br>
`DUMP AAAA BBBB` — display memory from address `AAAA` through `BBBB`

### Screen and text

`CLS` — clear the screen<br>
`FLUSH N` — scroll the text upward by `N` lines<br>
`CARRIAGE YYXX` — set the cursor position<br>
`TEXT XXXX [!]` — print the zero-terminated string located at address `XXXX`; option `!` starts output at the current cursor position<br>
`NL` — carriage return<br>
`XCG` — switch the character generator<br>
`POINTER XXXX` — set the structured-data pointer to address `XXXX`

### Indicators, sound, and timing

`LEDON` — turn on the RUS/LAT LED<br>
`LEDOFF` — turn off the RUS/LAT LED<br>
`BEEP NNMM` — generate a sound; `NN` is the duration and `MM` is the tone<br>
`PEW NNMM` — generate a sound; `NN` is the duration and `MM` is the tone<br>
`DELAY A` — delay for `A` video frames

### Port input and output

`IN XXXX YYYY ZZZZ` — read data from port addresses `YYYY` through `ZZZZ` into RAM beginning at address `XXXX`<br>
`OUT XXXX YYYY ZZZZ` — output data from RAM addresses `XXXX` through `YYYY`; the address beginning at `ZZZZ` is placed on ports PB and PC

### Files, directories, and scripts

`><name.extension>` — quickly open a file. Supported types include `.TXT`, `.SCP`, `.WBM`, `.BIN`, and `.RK*`. If no extension is specified, PeaceDOS launches the file from the `SYSTEM` directory; files there are stored without an extension but use the standard RK header<br>
`/` — set the current path<br>
`CAT` — list files in the root directory<br>
`MCAT ABCDE` — create a directory named `ABCDE`<br>
`ERASE ABCDE` — delete the file or directory named `ABCDE` (destructive; verify the target first)<br>
`HELP` — open the help file; also available with `F1`<br>
`LOAD XXXX ABC*` — load file `ABC*` into RAM beginning at address `XXXX`<br>
`SAVE XXXX YYYY ABC*` — save `YYYY` bytes beginning at address `XXXX` as file `ABC*`<br>
`CALL ABC*` — load file `ABC*` into RAM and execute it; option `L` enables compatibility mode<br>
`VIEW ABC*` — load and display text file `ABC*`<br>
`SCP ABC*` — load and interpret script `ABC*`<br>
`WBMP ABC*` — load and display image `ABC*`<br>
`PLAY ABC*` — play the melody stored in file `ABC*`<br>
`PWM 0..3F` — control the KR580VI53 PWM output at 27.7 kHz

### Script operations and system variable

`VAR X` — store hexadecimal value `X` in the system variable<br>
`MVAR X` — apply a logical AND mask with hexadecimal value `X` to the system variable<br>
`IVAR` — read a hexadecimal command-line parameter and store it in the system variable<br>
`CVAR` — read a character command-line parameter and store it in the system variable<br>
`PVAR` — display the character stored in the system variable<br>
`KEYSCAN` — wait for a key press and store its code in the system variable<br>
`IF A B` — compare the system variable with `A` and execute command `B` if they match<br>
`TASK XXXX` — set the address of the background task executed while the system is idle

### I2C

`I2CSTART AA` — select the device with address `AA`<br>
`I2CSTOP` — return the bus to the idle state<br>
`I2CTX [AA BB CC DD...]` — transmit data; if no argument is supplied, the current system-variable value is transmitted<br>
`I2CRX [!]` — receive data into the system variable; option `!` receives without acknowledgement (NACK)

### Monitor

`MONITOR` — exit to the Monitor control program

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `F1` | Open help |
| `СТР` | Clear the screen |
| `HOME` | Select video mode without line spacing |
| `↑` | Recall the previous command |
| `↓` | Display the current path |

## Special features

### Suppressing command echo

Prefix a script command with `@` to suppress command echo.

### `CALL` and the internal counter

When a program is started with the `CALL` command, PeaceDOS places the current value of its internal counter in processor register `A`. This is useful as a seed for a pseudo-random number generator.

### Programming an AT28C64

The `OUT` command sends data to a port and simultaneously displays a dump of the transferred data. Port output `PC7` emulates the write signal for an external memory chip. This function was designed for programming EEPROMs such as the AT28C64.

Connect the EEPROM as follows:

```text
PA0 - PA7 → D0 - D7
PB0 - PB7 → A0 - A7
PC0 - PC4 → A8 - A12
PC7       → /CE
/OE       → +5V
/WE       → GND
```

An example script is included in [`AT28C64/at28c64.scp`](AT28C64/at28c64.scp). This is an external programming circuit, not the monitor ROM socket. Verify wiring and back up the target EEPROM before writing.

### Music and PWM

Music playback uses the optional circuit based on the KR580VI53 timer shown below. The circuit supports amplitude control and provides one additional PWM channel. Do not assume that the unmodified Radio-86RK board provides this expanded circuit.

![KR580VI53 music synthesizer and PWM circuit](PWM53.jpg)

A `.MUS` file has the following format:

1. The first byte specifies the note-amplitude decay rate from `$01` through `$3F`.
2. Each following pair of bytes specifies the note duration in video frames and the note number.
3. Five octaves are available. C in octave zero has note index `0`.
4. `$FE` represents a pause.
5. `$FF` is the required end-of-melody marker.

The [`MUSIC/`](MUSIC/) directory contains example files and the `TRACKER.BIN` player. Copy `tracker.bin` and `dream.mus` to the current storage directory before using this example (see [tracker instructions](MUSIC/README.md)):

```text
CALL TRACKER.BIN DREAM.MUS
```

### I2C interface

I2C is implemented in software by bit-banging the VV55 parallel port. Add the following interface circuit to the computer to use I2C devices with PeaceDOS:

![I2C interface for an i8080-class computer](86RK_I2C.jpg)

The pull-up resistors may be reduced to **4.7 kΩ**.

Example scripts in [`I2C/`](I2C/): `PCF8563.SCP` (RTC), `PCF8563S.SCP` (set RTC parameters) and `SSD1306.SCP` (display). These features require the appropriate additional hardware.

## Programming in the PeaceDOS environment

### Calling OS commands from external programs

An external program can execute a PeaceDOS command by loading `HL` with the address of a zero-terminated command string and calling `<OS base address> + 3`.

Example for the Radio-86RK:

```asm
ORIGIN equ $0000
OS     equ $E000

ORG ORIGIN

LXI H, CMD_TITLE
CALL OS + 3
RET

CMD_TITLE: db 'TEXT 1000', $00

ORG $1000
TXT_TITLE: db 'HELLO WORLD!!!', $0A, $0D, $00
```

This mechanism allows an external program to load files and use other OS operations.

### Template engine

PeaceDOS includes a template engine for text output. It shortens strings and simplifies the display of structured data. Every text string must end with `$00`.

General control characters:

`$09` — tabulation, 8 characters<br>
`$0A` — line feed<br>
`$0D` — carriage return<br>
`$80` — display the following byte in hexadecimal format<br>
`$81` — display the following word in decimal format<br>
`$DF` — wait for a key press

The following control characters operate on the structured-data array addressed by `POINTER`:

`$F0-$FF` — display a character from `POINTER + offset 0..F`<br>
`$E0-$EF` — display the hexadecimal value of a byte from `POINTER + offset 0..F`<br>
`$DB` — display the value at address `POINTER` in binary format<br>
`$D8` — display `POINTER` in hexadecimal format<br>
`$D0-$D7` — display the decimal value of a word from `POINTER + offset 0..8`

Example template for a directory entry:

```asm
db $F0, $F1, $F2, $F3, $F4, $F5, $F6, $F7, " ", $F8, $F9, $FA, " ", $EB, " ", $ED, $EC, " ", $D7, $0A, $0D, $00
```

The first 12 bytes display the filename and extension. They are followed by the file attribute in hexadecimal format, the initial file cluster in hexadecimal format, the file length in decimal format, and the end of the line.

To display the next directory entry, move `POINTER` to the required record and invoke the template again. The same mechanism can display records from a structured database. PeaceDOS also uses templates to display memory dumps and loaded-file lengths.

### System variable

PeaceDOS provides one system variable. The results of `READ`, `KEYSCAN`, and `I2CRX` are stored in it. `IF` compares its argument with this variable.

`VAR`, `MVAR`, `IVAR`, and `CVAR` provide direct access to the variable. `PVAR` displays its value as a character on the command line.

If `WRITE` is used without data bytes, the current variable value is written to memory. If `I2CTX` is used without an argument, the current variable value is transmitted. For example, `WRITE 0000` writes the variable byte to address `$0000`.

### Background tasks

Simple background tasks run while the keyboard is being polled. Use `TASK XXXX` to specify the task address. If no key is pressed, PeaceDOS repeatedly performs a `CALL` to that address.

---

# Русский

## Обзор

PeaceDOS — компактная дисковая операционная система для архитектуры Intel 8080. В этом репозитории поддерживается исключительно реализация Радио-86РК Сергея Киселёва. Другие компьютеры и реализации не входят в область поддержки данного форка.

Операционная система помещается в **ПЗУ объёмом 8 КБ** и предоставляет командный интерпретатор и доступ к файлам через модуль CH376.

Основные возможности:

- операции с файлами и каталогами через CH376;
- стартовые и запускаемые вручную сценарии;
- шаблонизатор для вывода текста;
- программная реализация I2C через параллельный интерфейс i8255 / КР580ВВ55;
- отображение монохромной графики WBMP размером до 127 × 127 пикселей;
- воспроизведение музыки через таймер КР580ВИ53;
- выход ШИМ через таймер КР580ВИ53;
- вызов команд ОС из внешних программ;
- поддержка простых фоновых задач.

Готовые образы ПЗУ и стартовые файлы представлены для Радио-86РК.

## Аппаратная часть и установка ПЗУ

- [Радио-86РК Сергея Киселёва](https://github.com/skiselev/radio-86rk): характеристики, схемы, карта памяти и документация платы.
- Адаптер CH376 разработан для **ревизии платы 1.4**. Совместимость с другими ревизиями не гарантируется.
- Используйте ПЗУ монитора объёмом 8 КиБ (например 27C64 или AT28C64), настроенное согласно ревизии платы и типу микросхемы. В [документации Сергея Киселёва](https://github.com/skiselev/radio-86rk/blob/master/Project_Notes.md#monitor-and-font-roms) описаны требования к настройке JP1/JP2 для ревизии 1.4.
- PeaceDOS занимает весь диапазон ПЗУ `$E000–$FFFF` (8 КиБ). Не записывайте PeaceDOS в ПЗУ знакогенератора и не дополняйте образ по правилам оригинального монитора объёмом 2 КиБ.

Сохраните резервную копию исходного ПЗУ монитора. Запишите полный образ объёмом 8192 байта подходящим программатором, выполните проверку и установите микросхему при выключенном питании компьютера. Сохраните исходное ПЗУ для восстановления.

## Подключение CH376

Модуль CH376/CH376S с параллельным интерфейсом подключается к системной шине компьютера через адаптер. Необходимые сигналы: `D0–D7`, `A0`, `RD`, `WR`, `CS`, `+5V` и `GND`. Выводы `INT` и `RST` для работы PeaceDOS подключать не требуется.

**Перед включением питания:** сверьте распиновку модуля с распиновкой адаптера, проверьте ориентацию модуля и отсутствие короткого замыкания между +5V и GND. Не подключайте и не отключайте адаптер при включённом питании.

Плата адаптера CH376, распиновка и Gerber-файлы находятся в отдельном [репозитории адаптера CH376 для Радио-86РК](https://github.com/explit28/Radio-86RK_CH376-Adapter).

## Запуск и выбор языка

При запуске PeaceDOS проверяет наличие модуля CH376 и носителя информации.

- Если модуль и носитель готовы к работе, ОС загружает из корневого каталога и выполняет `AUTOEXEC.SCP`.
- Если модуль или носитель недоступен, выполняется стартовый сценарий из ПЗУ. Дисковые операции в этом режиме недоступны.

В репозитории находятся два варианта стартового сценария:

- `AUTOEXEC.SCP.EN` — сообщения на английском языке;
- `AUTOEXEC.SCP.RU` — сообщения на русском языке.

Скопируйте выбранный файл в корневой каталог USB-накопителя и переименуйте копию в `AUTOEXEC.SCP`.

В каталоге [`Радио-86РК/`](Радио-86РК/) находятся `peace.dos` и `peace.dos.en` (англоязычный вариант ПЗУ), оба объёмом 8192 байта. Также имеется отдельный файл `peace.dos_en`, отличия которого от `peace.dos.en` не документированы. Не следует считать эти два образа с английскими именами взаимозаменяемыми.

### Подготовка USB-накопителя

Подготовьте корневой каталог накопителя. Первые три файла находятся в каталоге [`Радио-86РК/`](Радио-86РК/):

| Файл на накопителе | Назначение |
| --- | --- |
| `AUTOEXEC.SCP` | Выбранный стартовый сценарий (см. выше) |
| `LOGO.WBM` | Стартовое изображение, используемое сценариями (`logo.wbm`) |
| `PEACEDOS.HLP` | Файл встроенной справки (`peacedos.hlp`) |
| `SYSTEM/` | Необязательный каталог программ без расширений в формате РК из [`SYSTEM/`](SYSTEM/) |

Каталог `SYSTEM/` можно скопировать вместе с программами без расширений. ZIP-архивы для их запуска не требуются. Дополнительные сценарии и примеры можно скопировать отдельно. Перед изменением содержимого накопителя сохраните резервную копию.

После запуска проверьте доступ к накопителю командой `CAT`, а справку откройте командой `HELP`. Для просмотра системных настроек используйте `SYSINFO`, для выхода в монитор — `MONITOR`. Стартовые сценарии выводят собственное меню; его клавиши следует отличать от горячих клавиш командной строки.

## Содержимое репозитория

| Путь | Содержимое |
| --- | --- |
| [`Радио-86РК/`](Радио-86РК/) | Образы ПЗУ, ZIP-архив, стартовые сценарии, логотип и справка для Радио-86РК |
| [`SYSTEM/`](SYSTEM/) | Программы без расширений в формате РК и ZIP-архивы |
| [`AT28C64/`](AT28C64/) | Сценарий программирования EEPROM AT28C64 |
| [`I2C/`](I2C/) | Примеры сценариев для устройств PCF8563 и SSD1306 |
| [`IMAGES/`](IMAGES/) | Примеры изображений WBMP |
| [`MUSIC/`](MUSIC/) | Музыкальные файлы, программа-трекер, архив трекера и инструкция |
| [`PWM53.jpg`](PWM53.jpg) | Схема музыкального синтезатора и ШИМ на КР580ВИ53 |
| [`86RK_I2C.jpg`](86RK_I2C.jpg) | Схема интерфейса I2C для компьютера класса i8080 |

## Разработка

PeaceDOS полностью написана на ассемблере Intel 8080 и предназначена для сборки в среде [Pretty Intel 8080 Assembler](https://svofski.github.io/pretty-8080-assembler/).

## Справочник команд

### Системная информация и память

`CHKMEM` — проверка памяти<br>
`SYSINFO` — вывод таблицы системных настроек<br>
`JUMP XXXX` — безусловный переход на адрес `XXXX`; ключ `L` включает режим совместимости<br>
`READ XXXX` — чтение байта из ячейки памяти `XXXX` и вывод на экран<br>
`WRITE XXXX [AA BB CC ...]` — запись массива данных в ОЗУ начиная с адреса `XXXX`; если данные не указаны, записывается текущее значение системной переменной<br>
`DUMP AAAA BBBB` — просмотр памяти с адреса `AAAA` по адрес `BBBB`

### Экран и текст

`CLS` — очистка экрана<br>
`FLUSH N` — прокрутка текста вверх на `N` строк<br>
`CARRIAGE YYXX` — установка позиции курсора<br>
`TEXT XXXX [!]` — вывод строки, завершающейся нулём, с адреса `XXXX`; ключ `!` начинает вывод с текущей позиции курсора<br>
`NL` — возврат каретки<br>
`XCG` — переключение знакогенератора<br>
`POINTER XXXX` — установка указателя структурированных данных на адрес `XXXX`

### Индикаторы, звук и задержки

`LEDON` — включить светодиод РУС/ЛАТ<br>
`LEDOFF` — выключить светодиод РУС/ЛАТ<br>
`BEEP NNMM` — звуковой сигнал; `NN` — длительность, `MM` — тон<br>
`PEW NNMM` — звуковой сигнал; `NN` — длительность, `MM` — тон<br>
`DELAY A` — задержка на `A` кадров

### Ввод и вывод через порты

`IN XXXX YYYY ZZZZ` — чтение данных из портов с адресами от `YYYY` до `ZZZZ` в ОЗУ начиная с адреса `XXXX`<br>
`OUT XXXX YYYY ZZZZ` — вывод данных из ОЗУ с адресов от `XXXX` до `YYYY`; адрес начиная с `ZZZZ` выводится через порты PB и PC

### Файлы, каталоги и сценарии

`><имя.расширение>` — быстрое открытие файла. Поддерживаются `.TXT`, `.SCP`, `.WBM`, `.BIN` и `.RK*`. Если расширение не указано, запускается файл из каталога `SYSTEM`; файлы в этом каталоге хранятся без расширения, но со стандартным заголовком РК<br>
`/` — установка текущего пути<br>
`CAT` — вывод каталога файлов корневой директории<br>
`MCAT ABCDE` — создание каталога с именем `ABCDE`<br>
`ERASE ABCDE` — удаление файла или каталога с именем `ABCDE` (проверьте имя перед удалением)<br>
`HELP` — вызов файла справки; также доступен по клавише `F1`<br>
`LOAD XXXX ABC*` — загрузка файла `ABC*` в ОЗУ начиная с адреса `XXXX`<br>
`SAVE XXXX YYYY ABC*` — сохранение `YYYY` байт начиная с адреса `XXXX` в файл `ABC*`<br>
`CALL ABC*` — загрузка файла `ABC*` в ОЗУ и его выполнение; ключ `L` включает режим совместимости<br>
`VIEW ABC*` — загрузка и просмотр текстового файла `ABC*`<br>
`SCP ABC*` — загрузка и интерпретация сценария `ABC*`<br>
`WBMP ABC*` — загрузка и отображение изображения `ABC*`<br>
`PLAY ABC*` — воспроизведение мелодии из файла `ABC*`<br>
`PWM 0..3F` — управление выходом ШИМ КР580ВИ53 с частотой 27,7 кГц

### Операции сценариев и системная переменная

`VAR X` — запись шестнадцатеричного значения `X` в системную переменную<br>
`MVAR X` — логическое И (маскирование) системной переменной значением `X`<br>
`IVAR` — чтение HEX-параметра командной строки и запись его в системную переменную<br>
`CVAR` — чтение символьного параметра командной строки и запись его в системную переменную<br>
`PVAR` — вывод символа, хранящегося в системной переменной<br>
`KEYSCAN` — ожидание нажатия клавиши и запись её кода в системную переменную<br>
`IF A B` — сравнение системной переменной с `A` и выполнение команды `B` при совпадении<br>
`TASK XXXX` — установка адреса фоновой задачи, выполняемой во время простоя

### I2C

`I2CSTART AA` — выбор устройства с адресом `AA`<br>
`I2CSTOP` — перевод шины в состояние ожидания<br>
`I2CTX [AA BB CC DD...]` — передача данных; если аргумент не указан, передаётся текущее значение системной переменной<br>
`I2CRX [!]` — приём данных в системную переменную; ключ `!` выполняет приём без подтверждения (NACK)

### Монитор

`MONITOR` — выход в управляющую программу «Монитор»

## Горячие клавиши

| Клавиша | Действие |
| --- | --- |
| `F1` | Вызов справки |
| `СТР` | Очистка экрана |
| `HOME` | Видеорежим без межстрочных интервалов |
| `↑` | Вызов предыдущей команды |
| `↓` | Вывод текущего пути |

## Особенности

### Отключение эха команд

Если перед командой в сценарии поставить символ `@`, эхо команды отключается.

### `CALL` и внутренний счётчик

При запуске программы командой `CALL` PeaceDOS помещает текущее значение внутреннего счётчика ОС в регистр процессора `A`. Это удобно использовать как начальное значение (seed) для генератора псевдослучайных чисел.

### Программирование AT28C64

Команда `OUT` передаёт данные в порт и одновременно выводит дамп переданных данных. Вывод `PC7` эмулирует сигнал записи для внешней микросхемы памяти. Эта функция разработана для программирования EEPROM, например AT28C64.

Подключение EEPROM:

```text
PA0 - PA7 → D0 - D7
PB0 - PB7 → A0 - A7
PC0 - PC4 → A8 - A12
PC7       → /CE
/OE       → +5V
/WE       → GND
```

Пример сценария находится в файле [`AT28C64/at28c64.scp`](AT28C64/at28c64.scp). Это внешняя схема программирования, а не панелька ПЗУ монитора. Перед записью проверьте подключение и сохраните резервную копию содержимого EEPROM.

### Музыка и ШИМ

Для воспроизведения музыки применяется дополнительная схема на таймере КР580ВИ53, приведённая ниже. Она позволяет управлять амплитудой и дополнительно предоставляет один канал ШИМ. Не следует считать, что эта расширенная схема уже имеется на стандартной плате Радио-86РК.

![Музыкальный синтезатор и ШИМ на КР580ВИ53](PWM53.jpg)

Файл `.MUS` имеет следующий формат:

1. Первый байт задаёт скорость затухания амплитуды ноты в диапазоне от `$01` до `$3F`.
2. Каждая последующая пара байт задаёт длительность звучания ноты в кадрах и номер ноты.
3. Доступны пять октав. Нота «До» нулевой октавы имеет индекс `0`.
4. Значение `$FE` обозначает паузу.
5. Значение `$FF` является обязательным признаком конца мелодии.

В каталоге [`MUSIC/`](MUSIC/) находятся примеры файлов и проигрыватель `TRACKER.BIN`. Скопируйте `tracker.bin` и `dream.mus` в текущий каталог накопителя перед запуском примера (см. [инструкцию](MUSIC/README.md)):

```text
CALL TRACKER.BIN DREAM.MUS
```

### Интерфейс I2C

Протокол I2C реализован программно через параллельный порт ВВ55. Для подключения устройств I2C к PeaceDOS добавьте в схему компьютера следующий модуль сопряжения:

![Интерфейс I2C для компьютера класса i8080](86RK_I2C.jpg)

Сопротивление подтягивающих резисторов можно уменьшить до **4,7 кОм**.

Примеры сценариев в каталоге [`I2C/`](I2C/): `PCF8563.SCP` (часы), `PCF8563S.SCP` (установка параметров часов), `SSD1306.SCP` (дисплей). Для работы необходимо соответствующее дополнительное оборудование.

## Программирование в среде PeaceDOS

### Вызов команд ОС из внешних программ

Внешняя программа может выполнить команду PeaceDOS. Для этого загрузите в регистровую пару `HL` адрес строки с командой, завершающейся нулём, и выполните вызов `<базовый адрес ОС> + 3`.

Пример для Радио-86РК:

```asm
ORIGIN equ $0000
OS     equ $E000

ORG ORIGIN

LXI H, CMD_TITLE
CALL OS + 3
RET

CMD_TITLE: db 'TEXT 1000', $00

ORG $1000
TXT_TITLE: db 'HELLO WORLD!!!', $0A, $0D, $00
```

Этот механизм позволяет внешним программам загружать файлы и использовать другие операции ОС.

### Шаблонизатор

PeaceDOS содержит шаблонизатор для вывода текста. Он сокращает длину строк и упрощает вывод структурированных данных. Каждая текстовая строка должна завершаться байтом `$00`.

Общие управляющие символы:

`$09` — табуляция, 8 символов<br>
`$0A` — перевод строки<br>
`$0D` — возврат каретки<br>
`$80` — вывод следующего байта в шестнадцатеричном формате<br>
`$81` — вывод следующего слова в десятичном формате<br>
`$DF` — ожидание нажатия клавиши

Следующие управляющие символы работают с массивом структурированных данных, адрес которого хранится в `POINTER`:

`$F0-$FF` — вывод символа из `POINTER + смещение 0..F`<br>
`$E0-$EF` — вывод шестнадцатеричного значения байта из `POINTER + смещение 0..F`<br>
`$DB` — вывод значения по адресу `POINTER` в двоичном формате<br>
`$D8` — вывод значения `POINTER` в шестнадцатеричном формате<br>
`$D0-$D7` — вывод десятичного значения слова из `POINTER + смещение 0..8`

Пример шаблона для вывода записи каталога:

```asm
db $F0, $F1, $F2, $F3, $F4, $F5, $F6, $F7, " ", $F8, $F9, $FA, " ", $EB, " ", $ED, $EC, " ", $D7, $0A, $0D, $00
```

Первые 12 байт выводят имя файла и расширение. Затем выводятся атрибут файла в шестнадцатеричном формате, начальный кластер файла в шестнадцатеричном формате, длина файла в десятичном формате и конец строки.

Чтобы вывести следующую запись каталога, переместите `POINTER` на нужную запись и снова вызовите шаблон. Аналогичный механизм подходит для вывода записей структурированной базы данных. PeaceDOS также использует шаблоны для вывода дампа памяти и длины загружаемых файлов.

### Системная переменная

В PeaceDOS доступна одна системная переменная. В неё записываются результаты команд `READ`, `KEYSCAN` и `I2CRX`. Команда `IF` сравнивает свой аргумент с этой переменной.

Команды `VAR`, `MVAR`, `IVAR` и `CVAR` позволяют напрямую работать с переменной. `PVAR` выводит её значение как символ в командной строке.

Если `WRITE` вызывается без данных, в память записывается текущее значение переменной. Если `I2CTX` вызывается без аргумента, передаётся текущее значение переменной. Например, `WRITE 0000` записывает байт из переменной по адресу `$0000`.

### Фоновые задачи

Простые фоновые задачи выполняются во время опроса клавиатуры. Команда `TASK XXXX` задаёт адрес фоновой задачи. Пока клавиши не нажаты, PeaceDOS повторно выполняет `CALL` по этому адресу.
