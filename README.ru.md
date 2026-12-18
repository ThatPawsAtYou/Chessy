<p align="center"><img src="assets/banner.svg" alt="Chessy — Играй. Учись. Совершенствуйся." width="100%"></p>

<p align="center"><a href="README.md">English</a> | [Русский](README.ru.md)</p>
<p align="center"><img src="assets/logo.svg" width="64" alt="Логотип Chessy"></p>

<p align="center"><a href="../../actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/ThatPawsAtYou/Chessy/release.yml?label=сборка" alt="Сборка"></a> <img src="https://img.shields.io/badge/Windows-Installer-0078D4?logo=windows"> <img src="https://img.shields.io/badge/Android-APK-3DDC84?logo=android"> <img src="https://img.shields.io/badge/License-MIT-blue"> <img src="https://img.shields.io/badge/Chess.js-rules-6366F1"></p>

**Chessy** — минималистичное тёмное приложение для шахматной игры, анализа позиций и тактических тренировок. Единая кодовая база React + TypeScript запускается в браузере, как приложение Windows или внутри Android-оболочки.

> Репозиторий — развиваемая стартовая версия. Уже реализованы легальные ходы, настройка локальной игры, история ходов, поворот доски и позиции задач. Глубокий анализ Stockfish, облачные аккаунты, анализ PGN с классификацией и работающие шахматные часы пока не подключены; вкладка движка это явно показывает.

## Возможности

| | Возможность | Статус |
|---|---|---|
| ♟ | Правила шахмат, шах, мат и ничья (`chess.js`) | Готово |
| ↔ | Поворот доски, подсказка легальных ходов, история, отмена и сброс | Готово |
| ♙ | Локальная игра с базовым компьютерным соперником и настройкой уровня | Готово (случайный легальный ход) |
| ✦ | Офлайн тактические задачи | Начальный набор |
| ◉ | Адаптивный тёмный интерфейс для ПК и телефона | Готово |
| ⚙ | Сборка Windows (Electron) и Android (Capacitor) | Настроена |
| 🧠 | Stockfish WASM, Multi-PV, точность и график оценки | В планах, движок не включён |

### Обозначения качества ходов

| Значок | Название | Цвет |
|:--:|---|---|
| !! | Блестящий | `#1BADA6` |
| ! | Отличный | `#5C8BB0` |
| ★ | Лучший | `#96BC4B` |
| ✓ | Хороший | `#96AF8B` |
| 📖 | Книжный | `#A88865` |
| ?! | Неточность | `#F7C631` |
| ? | Ошибка | `#E6912C` |
| ?? | Грубая ошибка | `#CA3431` |

В этой стартовой версии обозначения приведены как справочник; автоматическая оценка потери сантипешек появится после интеграции движка.

## Предпросмотр

Адаптивный интерфейс рассчитан на анализ за компьютером и игру на сенсорном экране. Запустите приложение локально, чтобы увидеть интерактивную доску. Макеты для галереи репозитория пока не подготовлены.

## Установка

Скачайте последний релиз из **GitHub Releases**:

- **Windows:** `Chessy-Setup-x64.exe` (установщик NSIS).
- **Android:** `Chessy-Android.apk` (APK с debug-подписью; разрешите установку из выбранного источника).

Релиз собирается при отправке тега `v*`. Сейчас Android-сборка — отладочная, она не подписана для публикации в Google Play. Перед распространением настройте ключи подписи и release-сборку.

## Разработка и сборка

Требования: Node.js 20+, npm; для Android — Android Studio/SDK и Java 21; для Windows-сборки — Windows (или GitHub Actions).

```bash
npm ci
npm run dev                  # браузер: http://localhost:5173
npm run build                # проверка типов и веб-сборка
npm run desktop:build        # установщик Windows NSIS (на Windows)
npx cap add android          # только при первичной настройке Android
npm run android:sync
# Откройте android/ в Android Studio или выполните:
cd android && ./gradlew assembleDebug
```

## Архитектура

- **Интерфейс и правила:** React, TypeScript, Vite, `chess.js`.
- **Windows:** Electron + electron-builder / NSIS.
- **Android:** Capacitor Android.
- **Графика:** `assets/logo.svg`, `assets/banner.svg`.

Предложения и сообщения об ошибках приветствуются. Английская документация: [README.md](README.md).