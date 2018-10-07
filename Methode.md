### Methode declaratie
Voorbeeld:

``` 
    public double calculateAnswer(double wingSpan, int numberOfEngines,
                                  double length, double grossTons) {
        //do the calculation here
    }
```

Verplichte elementen: 
- een return type
- een naam 
- een paar haakjes (), and 
- body tussen de accolades {}.

### Componenten van een methode-declaratie (in volgorde)

1. Modifiers — such as public, private, and others you will learn about later.
1. The return type — the data type of the value returned by the method, or void if the method does not return a value.
1. The method name—the rules for field names apply to method names as well, but the convention is a little different.
1. The parameter list in parenthesis — a comma-delimited list of input parameters, preceded by their data types, enclosed by parentheses, (). If there are no parameters, you must use empty parentheses.
1. An exception list — to be discussed later.
1. The method body, enclosed between braces — the method's code, including the declaration of local variables, goes here.

### Signatuur
De signatuur van een methode bestaat uit de volgende 2 componenten:
- name
- parameter types

De signatuur van het bovenstaande voorbeeld is:

    calculateAnswer(double, int, double, double)