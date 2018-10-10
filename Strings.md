String variabelen zijn nodig als je strings in runtime gewijzigd moeten worden. Dan kun je niet meer volstaan met statische textViews in xml.

**Syntax:**

      datatype naam = constante;

**Voorbeeld:**

      String achterNaam = "Jansen";

**Plaats in de code:**

      in de header van een methode

### Escape sequence

Een escape sequence gebruik je als je een karakter letterlijk wilt weergeven en niet wilt dat het door de compiler wordt geïnterpreteerd.

* \t - Insert a tab in the text at this point.
* \b - Insert a backspace in the text at this point.
* \n - Insert a newline in the text at this point.
* \r - Insert a carriage return in the text at this point.
* \f - Insert a formfeed in the text at this point.
* \' - Insert a single quote character in the text at this point.
* \" - Insert a double quote character in the text at this point.
* \\ - Insert a backslash character in the text at this point.

### Concatenatie

Je kunt strings met elkaar of met bv integers samenvoegen mbv het "+" teken:

    "Ik wil graag " + "2 koppen koffie."
    "Ik wil graag " + 2 + "koppen koppie."

