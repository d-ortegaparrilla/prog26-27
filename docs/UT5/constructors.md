# Constructors

Un **constructor** és un mètode especial que es crida **automàticament en crear un objecte** d'una classe, és a dir, en utilitzar la instrucció `new`. La seua funció és **inicialitzar l'objecte** i assegurar que els objectes sempre continguen valors vàlids.

Normalment s'utilitza un constructor per a donar valors inicials als atributs de l'objecte, o per a fer qualsevol altre procediment d'inici necessari per a crear un objecte completament format.

---

## 1. Característiques d'un constructor

* Té **el mateix nom que la classe** a la qual pertany.
* **No té tipus de retorn**: no pot retornar cap valor (ni tan sols s'escriu `void`).
* Es pot **sobrecarregar**: en una classe pot haver-hi diversos constructors amb diferent nombre o tipus de paràmetres.
* **No s'hereta** (ho veurem a la UT6).
* Habitualment es declara **`public`** perquè puga ser invocat des de qualsevol classe que vulga crear objectes.

Quan es crea un objecte en Java es fan automàticament les operacions següents:

1. Es **reserva memòria** per a l'objecte.
2. S'**inicialitzen els atributs** amb els valors per defecte del sistema (`0`, `false`, `null`...) o amb el valor indicat en la seua declaració.
3. Es **crida al constructor** de la classe (que pot ser un d'entre diversos).

---

## 2. Constructor per defecte

Totes les classes tenen constructor, encara que no l'escrivim. Si el programador no declara cap constructor, **Java en proporciona automàticament un per defecte**: públic, sense paràmetres i sense instruccions. En aquest cas els atributs no inicialitzats tenen els seus valors per defecte.

!!! warning "Important"
    Una vegada definim **qualsevol** constructor propi, Java **deixa de generar** el constructor per defecte. Si en la classe només hi ha un constructor amb paràmetres, `new MiClasse()` donarà error de compilació.

També podem escriure nosaltres un constructor sense paràmetres que done valors inicials concrets:

=== "Fitxer: `MiClasse.java`"

    ```java
    public class MiClasse {
        private int x;

        public MiClasse() { // constructor
            x = 10;
        }

        public int getX() {
            return x;
        }
    }
    ```

=== "Fitxer: `Principal.java`"

    ```java
    void main() {
        MiClasse obj1 = new MiClasse();
        MiClasse obj2 = new MiClasse();
        IO.println(obj1.getX() + ", " + obj2.getX()); // Mostra 10, 10
    }
    ```

L'operador `new` crea la instància de la classe: reserva espai en la memòria per a tots els seus atributs. Després, amb la instància ja creada, invoca el constructor perquè la inicialitze.

!!! tip "Constructor o setters?"
    És convenient fer la inicialització dels objectes mitjançant un constructor en lloc d'utilitzar mètodes *setters*: així ens assegurem que estem construint objectes vàlids des del primer moment. En canvi, és convenient utilitzar *setters* si es requereixen molts paràmetres o si encara no es disposa de tots ells en el moment d'instanciar l'objecte.

---

## 3. Constructor parametritzat

Un constructor sense paràmetres és útil en algunes situacions, però la majoria de vegades necessitarem un constructor que accepte **un o més paràmetres**. Els paràmetres s'afegeixen a un constructor de la mateixa manera que a un mètode: declarant-los entre parèntesis després del nom.

=== "Fitxer: `MiClasse.java`"

    ```java
    public class MiClasse {
        private int x;

        public MiClasse(int i) { // constructor parametritzat
            x = i;
        }

        public int getX() {
            return x;
        }
    }
    ```

=== "Fitxer: `Principal.java`"

    ```java
    void main() {
        MiClasse obj1 = new MiClasse(15);
        MiClasse obj2 = new MiClasse(28);
        IO.println(obj1.getX() + ", " + obj2.getX()); // Mostra 15, 28
    }
    ```

### 3.1 Exemple: moviment d'una fitxa del Parxís

=== "Constructor sense paràmetres"

    ```java
    public class Fitxa {
        private int casella;

        public Fitxa() { // constructor
            casella = 1;
        }

        public void avancar(int n) {
            casella += n;
        }

        public int casellaActual() {
            return casella;
        }
    }
    ```

    ```java
    void main() {
        Fitxa fitxa1 = new Fitxa();
        fitxa1.avancar(3);
        IO.println(fitxa1.casellaActual()); // Mostra 4
    }
    ```

    En la sentència `Fitxa fitxa1 = new Fitxa();` es crida al constructor, que és qui dona inicialment a `casella` el valor 1.

=== "Constructor parametritzat"

    ```java
    public class Fitxa {
        private int casella;

        public Fitxa(int n) { // constructor parametritzat
            casella = n;
        }

        public void avancar(int n) {
            casella += n;
        }

        public int casellaActual() {
            return casella;
        }
    }
    ```

    ```java
    void main() {
        Fitxa fitxa1 = new Fitxa(6);
        fitxa1.avancar(3);
        IO.println(fitxa1.casellaActual()); // Mostra 9
    }
    ```

    En aquest cas, en crear l'objecte `fitxa1` se li dona un valor a `casella`, que val inicialment 6.

### 3.2 Exemple: consum de combustible

Càlcul del combustible que consumiran dos vehicles diferents per a una distància donada:

=== "Fitxer: `Vehicle.java`"

    ```java
    public class Vehicle {
        private double consum; // combustible consumit en litres per km (l/km)

        // Constructor amb paràmetre
        public Vehicle(double litresPerKm) {
            consum = litresPerKm;
        }

        // Calcula el combustible necessari per a una distància donada
        public double consumTotal(int quilometres) {
            return quilometres * consum;
        }
    }
    ```

=== "Fitxer: `VehicleApp.java`"

    ```java
    void main() {
        Vehicle v1 = new Vehicle(0.015);
        Vehicle v2 = new Vehicle(0.045);

        double litres;
        int distancia = 1800;

        litres = v1.consumTotal(distancia);
        IO.println("Per a recórrer " + distancia + " km el vehicle 1 necessita "
                   + litres + " litres de combustible");

        litres = v2.consumTotal(distancia);
        IO.println("Per a recórrer " + distancia + " km el vehicle 2 necessita "
                   + litres + " litres de combustible");
    }
    ```

---

## 4. Sobrecàrrega de constructors

Igual que passa amb els mètodes, una classe pot tindre **diversos constructors** amb diferent llista de paràmetres. Així, en la classe `Fitxa` podríem haver posat els dos constructors anteriors:

```java
public class Fitxa {
    private int casella;

    public Fitxa() {
        casella = 1;
    }

    public Fitxa(int n) {
        casella = n;
    }
    // ...
}
```

i seria possible aquest codi:

```java
Fitxa fitxa1 = new Fitxa();  // L'atribut casella de la fitxa valdrà 1
Fitxa fitxa2 = new Fitxa(6); // L'atribut casella de la fitxa valdrà 6
```

Java decideix quin constructor executar segons els arguments que posem en el `new`. Quan hi ha diversos constructors, es poden **encadenar** utilitzant la paraula reservada `this(...)`, com veurem a l'apartat [La referència this](referencia_this.md).

---

## 5. Constructor de còpia

Es pot crear un objecte a partir d'un altre de la mateixa classe escrivint un **constructor de còpia**. Aquest constructor copia els atributs d'un objecte existent en l'objecte que s'està creant. Els constructors de còpia tenen **un únic paràmetre**: una referència a un objecte de la mateixa classe, que és des del qual volem copiar.

Per exemple, per a una classe `Data` podem escriure un constructor de còpia que permeta crear objectes amb els valors d'un altre ja existent:

```java
Data data = new Data(1, 1, 2011); // s'invoca el constructor amb paràmetres
Data data1 = new Data(data);      // s'invoca el constructor de còpia
```

=== "Fitxer: `Data.java`"

    ```java
    public class Data {
        private int dia;
        private int mes;
        private int any;

        // Constructor amb paràmetres
        public Data(int d, int m, int a) {
            dia = d;
            mes = m;
            any = a;
        }

        // Constructor de còpia
        public Data(final Data f) {
            dia = f.dia;
            mes = f.mes;
            any = f.any;
        }
    }
    ```

El constructor de còpia rep una referència a l'objecte que es vol copiar i assigna els seus atributs un a un a cada atribut de l'objecte creat. Observeu que, com que estem **dins de la classe `Data`**, podem accedir als atributs privats d'un altre objecte `Data` (`f.dia`).

Declarar el paràmetre com a `final` no és necessari. Cal tindre en compte que `final` només impedeix que dins del constructor es reassigne la referència `f` a un altre objecte (`f = ...`); **no impedeix** modificar els atributs de l'objecte original (`f.dia = 5` seguiria sent possible), així que la responsabilitat de no tocar-lo és nostra.

!!! info "Còpia vs assignació"
    La diferència amb `Data data1 = data;` és fonamental: amb l'assignació tindríem **un únic objecte** amb dues referències; amb el constructor de còpia tenim **dos objectes independents** amb els mateixos valors. Si després modifiquem `data1`, `data` no canvia.
