# BEWARE-v014b-Free-Camera-Cinematic-Toolkit
A developer / cinematic mode plugin for Unity games. Built as a BepInEx plugin.
🇷🇺 Русская версия
📌 Описание

Dev Mode добавляет в игру:
🎥 Свободную камеру (Free Fly Camera)
🎛 Панель управления (GUI)
🌤 Управление освещением
⏸ Пауза сцены

🎬 Базовый cinematic-режим
Мод предназначен для создания красивых сцен, видео и тестирования механик.

⚙ Требования
Unity игра (Mono, не IL2CPP)
Установленный BepInEx

📥 Установка
Установите BepInEx в папку игры.
Скопируйте DevMode.dll в:
BepInEx/plugins/
Запустите игру.

🎮 Управление
Клавиша	Действие
F6	Включить / выключить Dev Mode
ПКМ (зажать)	Вращение камеры
WASD	Перемещение
Q / E	Вверх / вниз
Shift	Ускорение
F8	Отключение пост-эффектов
P	Открыть меню паузы (для отображения курсора)
⚠ Важно

Курсор отображается в Dev Mode только после открытия меню паузы (P).
Клавиша F8 отключает эффекты капель дождя на стекле.
Чтобы вернуть эффекты стекла — необходимо перезапустить игру.
Мод экспериментальный и может конфликтовать с некоторыми системами камеры или погоды.

🧠 Технические особенности

Камера клонируется из основной
Игровые скрипты камеры удаляются
Сохраняется Skybox, Fog и PostProcessing
Используется Time.unscaledDeltaTime
Не вмешивается в основной игровой цикл

📂 Структура проекта
DevMode/
 ├── DevMode.cs
 ├── README.md
 └── LICENSE
💻 Открытый исходный код

Проект полностью open-source.

Вы можете:

Улучшить поведение камеры
Добавить запись keyframes
Сделать cinematic replay
Оптимизировать обработку эффектов
Расширить dev-панель
Pull Requests приветствуются.

📌 Планы развития

🎥 Keyframe Camera System
🎬 Smooth Cinematic Paths
🚗 Vehicle Physics Override
🐌 Slow Motion Controller
🎞 Replay System

🇷🇺 Дополнение к README
🧪 Тестирование

Мод протестирован на:
BEWARE v014b ([timecode 2:01 https://www.youtube.com/watch?v=wHHBbuixyx0](https://youtu.be/wDUkQ8RnQ-A?t=121))
Работоспособность на других версиях игры или других проектах не гарантируется.
Если вы используете мод на другой версии — возможны:
конфликты с камерой
некорректная работа эффектов

проблемы с курсором

сбои в переключении Dev Mode

Если вы протестировали мод на другой версии — пожалуйста, создайте issue или pull request.
🇬🇧 English Version

📌 Description
Dev Mode adds:
🎥 Free fly camera
🎛 Debug / developer panel
🌤 Lighting control
⏸ Scene pause

🎬 Basic cinematic mode
Designed for content creators, modders and technical testing.

⚙ Requirements
Unity Mono game (not IL2CPP)
BepInEx installed

📥 Installation
Install BepInEx into the game directory.

Place DevMode.dll inside:
BepInEx/plugins/
Launch the game.

🎮 Controls
Key	Action
F6	Toggle Dev Mode
Right Mouse (hold)	Rotate camera
WASD	Move
Q / E	Down / Up
Shift	Speed boost
F8	Disable post effects
P	Open pause menu (required to see cursor)
⚠ Important Notes

Cursor becomes visible in Dev Mode only after opening the in-game pause menu (P).
Pressing F8 disables windshield rain effects.
To restore windshield effects, you must restart the game.
This mod is experimental and may interfere with camera or weather systems.

🧠 Technical Details

Free camera is cloned from the main camera
Game camera scripts are removed
Skybox, fog and post-processing remain intact
Uses Time.unscaledDeltaTime
Does not modify core game loop
💻 Open Source
The project is fully open-source.
You are welcome to:
Improve camera logic
Add cinematic recording tools
Implement keyframe system
Improve effect handling
Extend the dev panel
Pull requests are welcome.

🇬🇧 README Addition
🧪 Tested On

This mod has been tested on:
BEWARE v014b ([timecode 2:01 https://www.youtube.com/watch?v=wHHBbuixyx0](https://youtu.be/wDUkQ8RnQ-A?t=121))

Compatibility with other versions or other Unity games is not guaranteed.
If you use the mod on a different version, you may encounter:
camera conflicts
post-processing issues
cursor visibility problems
unstable Dev Mode toggling

If you test it on another version, feel free to open an issue or submit a pull request.

⚖ Disclaimer

This project is not affiliated with the game developers.
Use at your own risk.
