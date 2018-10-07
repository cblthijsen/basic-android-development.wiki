In de cursus wordt gesproken over debugging mbv de DDMS maar die wordt niet meer ondersteund in de huidige versie van Android Studio, zie [Debug your app | Android Developers](https://developer.android.com/studio/debug/). De meldingen kunnen in plaats daarvan bekeken door onderin het scherm te klikken op > Run. 

![Screenshot Android Studio](https://github.com/cblthijsen/basic-android-development/blob/master/Debugging%20Android%20Studio.png)

Door links van het scherm met de meldingen te klikken op de knop 'Use Soft Wraps' kun je lange regels ook lezen.

Onder het tabblas Logcat vind je de volledige log van de telefoon. In de tabheader kun je een app-selectie opgeven en aangeven dat je wilt filteren op alleen events mbt de geselecteerde app:

![Screenshot AS Logcast](https://github.com/cblthijsen/basic-android-development/blob/master/Screenshot%202018-10-07%20at%2015.19.58.png)

### Breakpoints
Breakpoints kun je toevoegen in je Java-code door voor een regel te klikken. Er verschijnt dan een rode punt. Als je de app runt in debug-modus  dan stopt hij bij ieder breakpoint en laat onderin het scherm op het tabblad '5:Debug'de waarde van alle variabelen zien. Bovenin het window kun je kiezen hoe je na het breakpoint verder wilt gaan.
![Debug window](https://github.com/cblthijsen/basic-android-development/blob/master/Screenshot%202018-10-07%20at%2017.00.26.png)