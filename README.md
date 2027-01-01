# Diskinity

Diskinity is a local browser audio player with animated disc artwork, a reorderable queue and a background that adapts to album colors. Audio files stay on your device.

Diskinity представляет собой браузерный аудиоплеер с анимированным диском, очередью с изменяемым порядком и фоном, который подстраивается под цвета обложки. Аудиофайлы остаются на вашем устройстве.

## Preview / Скриншот

![Diskinity player preview](preview.png)

The preview demonstrates the interface with a locally loaded track. Audio is not distributed with the project.

На скриншоте показан интерфейс с локально открытым треком. Аудиозаписи в состав проекта не входят.

## Getting started / Запуск

Open `index.html` in a modern browser, then select audio files or drag them onto the player. You can also use the published GitHub Pages site when deployment is enabled.

Откройте `index.html` в современном браузере, затем выберите аудиофайлы или перетащите их в плеер. После настройки публикации можно пользоваться сайтом GitHub Pages.

## Features / Возможности

- Local audio playback and cover extraction from supported tags.
- Воспроизведение локальных файлов и извлечение обложек из поддерживаемых тегов.
- Queue reordering, track navigation and repeat modes for the current track or the full queue.
- Изменение порядка очереди, переключение треков и повтор одного трека или всей очереди.
- Animated disc artwork with stationary reflections and adaptive colors.
- Анимация диска с неподвижными бликами и адаптивными цветами.
- Responsive layout, keyboard controls and a fullscreen button.
- Адаптивная вёрстка, управление с клавиатуры и кнопка полного экрана.

## Controls / Управление

Use Space for playback, Left and Right for track navigation, Up and Down for volume, M for mute and 0 to return to the start. Browser support determines which audio formats can be played.

Пробел управляет воспроизведением, стрелки влево и вправо переключают треки, стрелки вверх и вниз меняют громкость, M отключает звук, а 0 возвращает к началу. Поддержка аудиоформатов зависит от браузера.

## Deployment / Публикация

The GitHub Actions workflow deploys `index.html` to GitHub Pages on pushes to the default branch. In repository Settings, open Pages and select GitHub Actions as the build source.

Workflow GitHub Actions публикует `index.html` в GitHub Pages при отправке изменений в основную ветку. В настройках репозитория откройте Pages и выберите GitHub Actions как источник сборки.
