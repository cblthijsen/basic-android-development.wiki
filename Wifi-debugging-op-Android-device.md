### ADB wifi bridge starten in (Pixelbook) terminal:

     ./Android/Sdk/platform-tools/adb start-server

### Connectie maken

USB-debugging moet aan staan op de telefoon.
De connectie moet iedere keer opnieuw worden opgezet.

Run in Terminal (Pixelbook):

      ./Android/Sdk/platform-tools/adb connect 192.168.178.120

De eerste keer dat je dit commando uitvoert kun je deze melding krijgen:
> failed to authenticate

Deze kun je negeren.

Op de telefoon krijg je nu de vraag of je debugging op het apparaat toestaat. Accepteer deze en het apparaat wordt zichtbaar als debugging apparaat in Android Studio.

Je kunt in Terminal controleren of alles goed werkt door de adb apparaten op te vragen met dit commando:

      ./Android/Sdk/platform-tools/adb devices

### Bij errors:

ADB server stoppen en opnieuw starten:

     ./Android/Sdk/platform-tools/adb kill-server
     ./Android/Sdk/platform-tools/adb start-server

Daarna connectie opnieuw opzetten:

     ./Android/Sdk/platform-tools/adb connect 192.168.178.120

