# Динозаврик — игра для Android

Игра-раннер в стиле Chrome Dino, собранная в нативный APK (WebView-обёртка).

## Установка
Скачайте `DinoGame.apk`, перенесите на телефон и откройте (разрешите установку из неизвестных источников). Требуется Android 5.0+.

## Как играть
- Тап по экрану — прыжок
- Перепрыгивайте кактусы, после 400 очков появляются птицы
- Скорость растёт со счётом; рекорд сохраняется

## Сборка из исходников
```
javac --release 11 -cp $ANDROID_HOME/platforms/android-34/android.jar -d build/obj src/com/dino/game/*.java
d8 --release --lib android.jar --min-api 21 --output build/apk build/obj/com/dino/game/*.class
aapt2 link -o unsigned.apk -I android.jar --manifest AndroidManifest.xml -A app --min-sdk-version 21 --target-sdk-version 34
zip -j unsigned.apk build/apk/classes.dex
zipalign -f 4 unsigned.apk aligned.apk
apksigner sign --ks debug.keystore --out DinoGame.apk aligned.apk
```
