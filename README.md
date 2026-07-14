# Семейный бюджет

Интерактивный мобильный калькулятор семейного бюджета для Android.

## Возможности

- **Обзор** — доходы, расходы, баланс месяца и диаграмма по категориям
- **Операции** — добавление доходов и расходов с категориями
- **Копилки** — цели накопления с прогрессом, пополнением и снятием
- **Настройки** — светлая/тёмная тема, управление категориями и копилками
- **Пользовательское соглашение** — при первом запуске

## Сборка APK

### Android Studio (рекомендуется)

1. Откройте папку `family-budget` в Android Studio
2. Дождитесь синхронизации Gradle
3. **Build → Build Bundle(s) / APK(s) → Build APK(s)**
4. APK: `app/build/outputs/apk/debug/app-debug.apk`

### Командная строка

```bat
cd family-budget
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
set ANDROID_HOME=<путь к Android SDK>
gradlew.bat assembleDebug
```

Release APK:

```bat
gradlew.bat assembleRelease
```

## Стек

- Kotlin
- Jetpack Compose + Material 3
- Room (локальная БД)
- DataStore (настройки и соглашение)

## Минимальная версия Android

API 26 (Android 8.0)
