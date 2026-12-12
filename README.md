# Планя (Plania) — Android-планировщик уроков с ИИ

Android-приложение для подготовки планов и конспектов уроков. Генерация текста делается через **Gemini API**, результат можно отредактировать, сохранить в папки и вывести в PDF/печать или RTF.

## Что умеет

- генерация плана урока по теме и параметрам с помощью Gemini API;
- шаблоны уроков и папки для хранения планов (локальная база Room);
- ввод голосом и по фото;
- вывод в PDF/печать и RTF с таблицами (рендер Markdown-таблиц в HTML `<table>` и RTF, A4);
- автоматические проверки в CI: unit-тесты, lint, сборка debug APK.

## Стек

Kotlin · Jetpack Compose · Room · Navigation · Coroutines · OkHttp + Moshi · Markwon · Gemini API · GitHub Actions

## Структура репозитория

- `source_snapshot/` — полный исходный код проекта (Gradle).
- `MKSH_Planner_build_ready.zip` — снимок исходников, из которого CI собирает APK (`.github/workflows/build-apk.yml`).
- `AUDIT_v1.2.0.md`, `RELEASE_v1.4.1.md` — заметки по аудиту и релизам.

## Сборка

JDK 17.

```bash
cd source_snapshot
cp .env.example .env     # и вписать свой GEMINI_API_KEY
./gradlew testDebugUnitTest assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.

> Ключ API не хранится в репозитории: он берётся из локального `.env` (в CI — из GitHub Secrets).

## О разработке

Проект собран с активным использованием ИИ-ассистентов (постановка задач, проверка результата, тесты, релизные заметки, CI).
