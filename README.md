# Смаколик

Android-застосунок для кулінарних рецептів: категорії, фото, інгредієнти з кількістю, примітки,
поширення в месенджери, щотижневий бекап у Google Диск.

## Збірка

```sh
./gradlew :app:assembleDebug        # APK: app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:testDebugUnitTest    # тести без пристрою
```

`./gradlew :app:connectedDebugAndroidTest` після тестів **видаляє застосунок з пристрою разом із рецептами**.
Запускайте його лише на емуляторі.

## Налаштування Google Диска (один раз)

Без цього все працює, крім бекапу. У [Google Cloud Console](https://console.cloud.google.com/):

1. Створіть проєкт.
2. **APIs & Services → Library**: увімкніть **Google Drive API**.
3. **Google Auth Platform**: заповніть назву й контактний email, тип аудиторії **External**.
4. **Data Access**: додайте scope `https://www.googleapis.com/auth/drive.file`.
5. **Clients → Create client → Android**:
   - Package name: `ua.smakolyk.recipes`
   - SHA-1: з команди нижче
6. **Audience → Publish app**. Не лишайте статус Testing: там дозвіл діє лише 7 днів, і щотижневий бекап зупиниться.

```sh
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android | grep SHA1
```

Client ID у код вставляти не треба: Google впізнає застосунок за назвою пакета й підписом.
Для збірки з іншим ключем (інший комп'ютер, release) створіть ще один Android-клієнт з її SHA-1.

## Як влаштований бекап

- Перший запускається одразу після підключення акаунта, далі раз на 7 днів, коли є мережа й заряд.
- Це ZIP (`recipes.json` і фото) у папці «Смаколик — бекапи». Зберігаються останні 5.
- Якщо рецептів немає, бекап пропускається, щоб не витіснити справжні.
- Відновлення замінює всі рецепти на телефоні.

## Зміна схеми бази

Після зміни сутностей у `data/Entities.kt` підніміть `version` в `AppDatabase` і додайте `Migration`.
Схеми кожної версії лежать в `app/schemas`.
