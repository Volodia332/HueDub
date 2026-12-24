# Компоненты обработки звука

В самом файле «Голос Студио» нет установщиков Equalizer APO и сторонних аудиоплагинов. Мастер проверяет, какие компоненты уже есть на компьютере, и предлагает скачать недостающие. Перед установкой можно посмотреть список и отменить операцию.

| Компонент и сайт автора | Для чего нужен |
|---|---|
| [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) · Jonas Thedering | Применяет фильтры к выбранному микрофону в Windows. |
| [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) · Microsoft | Библиотеки для работы плагинов. Если они уже есть, отдельная установка может не понадобиться. |
| [ReaPlugs](https://www.reaper.fm/reaplugs/) · Cockos | Необязательные плагины. ReaDelay нужен стандартному «Эху» и добавляет отражение некоторым другим эффектам пульта. Если в цепочке есть ReaGate, доступны его параметры. Мастер эти плагины не скачивает. |

Начиная с 4.12.6 на Windows x64 программа больше не скачивает TDR Kotelnikov, TDR Nova и LoudMax: их работу выполняет встроенный модуль. Если они стоят от прежней версии, программа их не удаляет. На Windows ARM64 мастер по-прежнему предлагает [TDR Kotelnikov](https://www.tokyodawn.net/tdr-kotelnikov/), [TDR Nova](https://www.tokyodawn.net/tdr-nova/) (Tokyo Dawn Records) и [LoudMax](https://loudmax.blogspot.com/) (Thomas Mundt).

Условия использования, лицензии и исходный код открытых компонентов доступны на сайтах авторов. В программу не включены файлы игры Dub Together.

## Как проверяются файлы

В каждом выпуске есть список загрузок `components.json` и его подпись `components.json.sig`. Список содержит адреса, размеры и SHA‑256 файлов. Для архивов перечислены также конкретные библиотеки, которые должны быть внутри, и их контрольные суммы.

Установщик Microsoft дополнительно проверяется по подписи и сведениям о продукте. Если вручную выбрать другой файл, программа может принять только более новую подходящую версию с действительной подписью Microsoft.

Удаление «Голос Студио» оставляет отдельно установленные программы и фильтры на месте. Если хочешь отключить обработку, выключи её до удаления в главном окне.

## Встроенные модули для микрофона

**Громкость и свист.** Модуль `GolosDynV1` написан для «Голос Студио». Он приглушает паузы, выравнивает громкость, смягчает свистящие звуки и защищает от перегруза. Модуль читает настройки, сохранённые для ReaGate, TDR Kotelnikov, TDR Nova и LoudMax, но их кода в нём нет.

**Шумодав.** Модуль `GolosCleanV1` убирает фоновый шум. Он основан на [DeepFilterNet3](https://github.com/Rikorose/DeepFilterNet) (Hendrik Schröter, лицензии MIT и Apache 2.0) и уже находится внутри программы. Тексты лицензий всех его частей собраны в файле [GolosClean.NOTICE.txt](GolosClean.NOTICE.txt).

Начиная с 4.12.1 в приложении есть два модуля для Equalizer APO на Windows x64. `GolosVoiceV2` меняет высоту и тембр, `GolosColorV1` добавляет окраску для радио, рации и телефона. Установка модулей выполняется по выбору пользователя. Для работы с файлами WAV они не нужны.

В сборку входит следующее уведомление об использовании кода для взаимодействия с аудиоплагинами.

```text
Copyright 2020 Michael Fabian 'Xaymar' Dirks <info@xaymar.com>

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
