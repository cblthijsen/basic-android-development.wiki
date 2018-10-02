De wifi ADB bridge moet iedere keer opnieuw worden opgezet

Run in Terminal:

    ```./Android/Sdk/platform-tools/adb connect 192.168.178.120```

De eerste keer dat je dit commando uitvoert kun je deze melding krijgen:
> failed to authenticate

Deze kun je negeren.

Op de telefoon krijg je nu de vraag of je debugging op het apparaat toestaat. Accepteer deze en het apparaat wordt zichtbaar als debugging apparaat in Android Studio.

Je kunt in Terminal controleren of alles goed werkt door de adb apparaten op te vragen met dit commando:

    ```./Android/Sdk/platform-tools/adb devices```