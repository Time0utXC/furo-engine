# furo-engine

Сборка [CEF](https://github.com/chromiumembedded/cef) для Windows x64 с кодеками H.264, AAC и HEVC. Нужна личному браузеру Furo: в официальных сборках CEF этих кодеков [нет](https://github.com/chromiumembedded/cef/issues/3559).

Скрипты взяты из [anomalyco/cef-builds](https://github.com/anomalyco/cef-builds) (коммит `86a7f32`, лицензия MIT). Отличия: только Windows x64, другая версия CEF, `libcef.dll` компонуется с полной оптимизацией ThinLTO, как `chrome.dll` в Chrome (`optimize_libcef` в `scripts/cef-build.sh`). В черновик релиза сборка попадает, только если отметить `publish`.

## Как собрать

1. Записать версию в `CEF_VERSION`, как в именах [официальных архивов](https://cef-builds.spotifycdn.com/index.html).
2. Запустить *Actions → Build CEF*. Первая сборка ветки занимает около суток, следующие начинаются с готовых объектов прошлой.
3. Забрать архив `cef-distrib-windows64` со страницы запуска.

Если сборка упала, её можно продолжить: *Re-run failed jobs* или параметры `resume_run` и `resume_part` (промежуточное дерево хранится 7 дней).

## Лицензии

Скрипты под MIT, см. `LICENSE`. CEF и Chromium под BSD, FFmpeg под LGPL. H.264, AAC и HEVC во многих странах защищены патентами.
