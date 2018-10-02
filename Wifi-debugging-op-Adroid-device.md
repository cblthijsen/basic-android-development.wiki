De wifi ADB bridge moet iedere keer opnieuw worden opgezet

Run this command on Terminal:

   ./Android/Sdk/platform-tools/adb connect 192.168.178.120

The first time you run this command, it may say “failed to authenticate.” Just accept the debugging prompt on your device, and ignore the message. Your device will now appear in Android Studio as a device for debugging.
You can verify that everything worked correctly with the following command:

   ./Android/Sdk/platform-tools/adb devices