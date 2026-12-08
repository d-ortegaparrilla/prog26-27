# Mètodes d'instància

Un **mètode** és una operació que pot realitzar un objecte determinat. Quan invoquem un mètode sobre un objecte (també es diu **enviar-li un missatge**), el control del programa passa a aquest mètode i el manté fins que el mètode finalitza o s'executa una instrucció `return`.

A la UT3 vam aprendre a escriure funcions `static`. Ara escriurem mètodes **sense `static`**: són els **mètodes d'instància**, que s'invoquen sobre un objecte concret i que poden accedir directament als atributs d'aquest objecte.

---

## 1. Invocació de mètodes

Perquè un mètode puga treballar, normalment cal passar-li unes dades en forma d'**arguments** (o paràmetres), separats per comes. Exemples de crides:

```java
pilota.botar();                       // sense arguments
elMeuCotxe.accelerar(10);
fitxa.menjar(posicio15);
partida.comencarPartida("18:15", colors);
```

La sintaxi general és:

```java
objecte.metode(arguments);
```

---

## 2. Definició de mètodes

Els mètodes d'una classe es defineixen dins d'ella. Cal indicar:

* Un **modificador d'accés** (`public`, `private`, `protected` o cap), igual que amb els atributs i la pròpia classe.
* Un **tipus de retorn**, que indica quin tipus de valor retorna el mètode mitjançant `return` (un enter, una cadena, un valor lògic, un objecte...). Si el mètode no retorna cap valor s'utilitza **`void`**.
* El **nom** del mètode (en *camelCase*) i la **llista de paràmetres** entre parèntesis.

### 2.1 Exemple: la classe `Cotxe`

```java
public class Cotxe {
    int rodes;
    private double velocitat; // per defecte val 0
    String nom;
    protected String adreca;

    /* Augmenta la velocitat */
    public void accelerar(double quantitat) {
        velocitat += quantitat; // velocitat = velocitat + quantitat
    }

    /* Disminueix la velocitat */
    public void frenar(double quantitat) {
        velocitat -= quantitat; // velocitat = velocitat - quantitat
    }

    /* Retorna la velocitat */
    public double obtindreVelocitat() {
        return velocitat;
    }
}
```

```java
void main() {
    Cotxe elMeuCotxe = new Cotxe();
    elMeuCotxe.accelerar(12);
    elMeuCotxe.frenar(5);
    IO.println(elMeuCotxe.obtindreVelocitat()); // Mostra 7.0
}
```

En la classe anterior, els mètodes `accelerar` i `frenar` són de tipus `void`, per això no tenen sentència `return`. En canvi, el mètode `obtindreVelocitat` és de tipus `double` i el seu resultat es retorna amb `return`.

Fixeu-vos que dins dels mètodes accedim a `velocitat` directament, sense posar cap objecte davant: **dins d'un mètode d'instància, el nom d'un atribut fa referència a l'atribut de l'objecte sobre el qual s'ha invocat el mètode**. Si cridem `elMeuCotxe.accelerar(12)`, la `velocitat` que es modifica és la d'`elMeuCotxe`.

Versió UML de la classe `Cotxe`:

![Versió UML de la classe Cotxe](images/uml_cotxe.png){ style="display: block; margin: 1.5em auto; max-width: 300px; width: 100%; border-radius: 4px;" }

---

## 3. Valor de retorn

Els mètodes poden retornar valors de tipus primitius (`int`, `short`, `double`...), `String`, arrays i, fins i tot, objectes. En tots els casos és la instrucció `return` qui fa aquesta tasca. En el cas d'arrays i objectes, el que es retorna és una **referència** a aquest array o objecte.

```java
public class Matematiques {
    public double factorial(int n) {
        double resultat = 1;
        for (int i = 2; i <= n; i++) {
            resultat *= i; // resultat = resultat * i
        }
        return resultat;
    }
}
```

```java
void main() {
    int num = 25;
    Matematiques m1 = new Matematiques();
    double x = m1.factorial(num); // En x s'emmagatzema el resultat
    IO.println(x);
}
```

En l'exemple anterior, la variable `num` és l'argument que necessita el mètode `factorial` per a calcular el resultat. El valor de `num` es copia en el paràmetre `n`, que és l'encarregat d'emmagatzemar i utilitzar aquest valor dins del mètode.

!!! note "Repàs"
    Tot el que vam estudiar a la UT3 sobre [pas de paràmetres](../UT3/pas_parametres.md) i [valor de retorn](../UT3/valor_retorn.md) és vàlid també per als mètodes d'instància. A l'apartat [Paràmetres i àmbit](ambit_parametres.md) veurem què passa quan el que passem a un mètode és un **objecte**.

---

## 4. Sobrecàrrega de mètodes

Igual que amb les funcions estàtiques (vegeu la [sobrecàrrega a la UT3](../UT3/sobrecarrega.md)), una classe pot declarar més d'un mètode amb el mateix nom sempre que tinguen **paràmetres diferents** (en nombre i/o en tipus). Aquesta característica s'anomena **sobrecàrrega de mètodes** (*overloading*). Els mètodes sobrecarregats es diferencien pel nombre i el tipus dels arguments que es passen en la invocació:

```java
public class Matematiques {
    public int suma(int x, int y) {
        return x + y;
    }

    public double suma(double x, double y) {
        return x + y;
    }

    public double suma(double x, double y, double z) {
        return x + y + z;
    }
}
```

La classe `Matematiques` té tres versions del mètode `suma`: una que suma dos `int`, una altra que suma dos `double` i una altra que suma tres `double`. Des del codi es pot utilitzar qualsevol de les tres segons convinga:

```java
Matematiques m = new Matematiques();
IO.println(m.suma(2, 3));          // Crida a suma(int, int)       → 5
IO.println(m.suma(2.5, 3.1));      // Crida a suma(double, double) → 5.6
IO.println(m.suma(1.0, 2.0, 3.0)); // Crida a suma(double, double, double) → 6.0
```

!!! warning "El tipus de retorn no compta"
    Dos mètodes no es poden diferenciar només pel tipus de retorn. `int calcula(int a)` i `double calcula(int a)` provocarien un error de compilació.
