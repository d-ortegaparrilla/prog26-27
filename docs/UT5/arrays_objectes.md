# Arrays d'objectes

L'estructura d'emmagatzematge estàtica **array** que vam estudiar en la UT4 també es pot utilitzar quan hem de treballar amb una gran quantitat d'objectes de la mateixa classe.

---

## 1. Declaració i instanciació

La declaració i instanciació d'un array d'objectes es fa igual que la de qualsevol altre array, indicant com a tipus el nom de la classe:

```java
NomClasse[] nc = new NomClasse[3];
```

D'aquesta manera s'ha declarat i instanciat un array de 3 objectes de la classe `NomClasse`.

!!! warning "Instanciar l'array no crea els objectes"
    L'instrucció `new NomClasse[3]` només reserva memòria per a **3 referències**, no per a 3 objectes. Com que un array s'inicialitza amb el valor per defecte del seu tipus, i el valor per defecte d'una referència és `null`, totes les posicions de l'array valen **`null`** fins que hi creem un objecte amb `new`.

![Un array d'objectes conté referències: valen null fins que es crea cada objecte](images/array_objectes.png){ style="display: block; margin: 1.5em auto; max-width: 750px; width: 100%; border-radius: 4px;" }

Si intentem accedir a un atribut o a un mètode a través d'una posició que encara val `null`, el programa s'aturarà amb l'error `NullPointerException`:

```java
Ordinador[] ord = new Ordinador[4];
IO.println(ord[1].getMarca());   // ERROR en execució: NullPointerException
```

---

## 2. Creació de cada objecte

A continuació, s'ha de crear cada objecte per separat. Per a fer-ho, podem utilitzar qualsevol dels constructors que s'hagen definit en la classe (per defecte, parametritzat, de còpia):

```java
// Creació del primer objecte amb el constructor per defecte
nc[0] = new NomClasse();

// Creació del segon objecte amb el constructor parametritzat
nc[1] = new NomClasse(atribut1, atribut2, ...);

// Creació del tercer objecte, còpia del primer, amb el constructor de còpia
nc[2] = new NomClasse(nc[0]);
```

---

## 3. Exemple: col·lecció d'ordinadors

Volem crear un programa que permeta treballar amb una col·lecció de 4 ordinadors, els atributs privats dels quals són `marca`, `processador` i `pantalla`. La classe `Ordinador` proporciona els getters i setters corresponents (`getMarca()`, `setMarca(...)`, etc.).

Per a declarar i instanciar un array de 4 ordinadors, farem el següent:

```java
Ordinador[] ord = new Ordinador[4];
```

Si disposem d'un constructor parametritzat, la creació del primer dels objectes de la classe `Ordinador` seria:

```java
ord[0] = new Ordinador("Toshiba", "Intel", "TFT");
```

Si només disposem del constructor per defecte, haurem de crear l'objecte i, després, assignar valor als seus atributs mitjançant els setters:

```java
ord[0] = new Ordinador();
ord[0].setMarca("Toshiba");
ord[0].setProcessador("Intel");
ord[0].setPantalla("TFT");
```

De la mateixa manera es poden assignar valors als atributs de la resta d'objectes (`ord[1]`, `ord[2]` i `ord[3]`).

Finalment, si volem mostrar per pantalla, per exemple, la marca de cadascun dels objectes, és recomanable utilitzar una estructura de control repetitiva (`for`, `while` o `do-while`) i consultar-la amb el getter:

```java
for (int i = 0; i < ord.length; i++) {
    IO.println("Marca: " + ord[i].getMarca());
}
```

Observeu que `ord[i]` és una referència a un objecte `Ordinador` i, per tant, s'utilitza exactament igual que qualsevol altra referència: `ord[i].metode()`.

---

## 4. Exemple complet

El programa següent crea una col·lecció de 4 ordinadors amb atributs privats, demana les dades per teclat i, a continuació, les mostra totes. També cerca els ordinadors d'una marca determinada.

=== "Fitxer: `Ordinador.java`"

    ```java
    public class Ordinador {
        private String marca;
        private String processador;
        private String pantalla;

        // Constructor per defecte
        public Ordinador() {
        }

        // Constructor parametritzat
        public Ordinador(String marca, String processador, String pantalla) {
            this.marca = marca;
            this.processador = processador;
            this.pantalla = pantalla;
        }

        // Constructor de còpia
        public Ordinador(Ordinador o) {
            this.marca = o.marca;
            this.processador = o.processador;
            this.pantalla = o.pantalla;
        }

        public String getMarca() {
            return marca;
        }

        public void setMarca(String marca) {
            this.marca = marca;
        }

        public String getProcessador() {
            return processador;
        }

        public void setProcessador(String processador) {
            this.processador = processador;
        }

        public String getPantalla() {
            return pantalla;
        }

        public void setPantalla(String pantalla) {
            this.pantalla = pantalla;
        }

        public String mostrar() {
            return marca + " - " + processador + " - " + pantalla;
        }
    }
    ```

=== "Fitxer: `Principal.java`"

    ```java
    void main() {
        final int NUM_ORDINADORS = 4;
        Ordinador[] ord = new Ordinador[NUM_ORDINADORS]; // 4 referències a null

        // Creació de cada objecte amb les dades introduïdes per teclat
        for (int i = 0; i < ord.length; i++) {
            IO.println("Ordinador " + (i + 1) + ":");
            String marca = IO.readln("  Marca: ");
            String processador = IO.readln("  Processador: ");
            String pantalla = IO.readln("  Pantalla: ");
            ord[i] = new Ordinador(marca, processador, pantalla);
        }

        // Llistat de tots els ordinadors
        IO.println("\nLlistat d'ordinadors:");
        for (int i = 0; i < ord.length; i++) {
            IO.println((i + 1) + ". " + ord[i].mostrar());
        }

        // Cerca per marca
        String marcaBuscada = IO.readln("\nMarca a cercar: ");
        int trobats = 0;
        for (Ordinador o : ord) {
            if (o.getMarca().equalsIgnoreCase(marcaBuscada)) {
                IO.println(o.mostrar());
                trobats++;
            }
        }
        IO.println("S'han trobat " + trobats + " ordinadors de la marca " + marcaBuscada + ".");
    }
    ```

!!! note "El bucle `for-each` amb arrays d'objectes"
    En la cerca hem utilitzat un bucle `for-each`. En cada iteració, la variable `o` rep una **còpia de la referència** guardada en l'array, de manera que apunta al mateix objecte. Per això, encara que amb `for-each` no podem canviar quin objecte hi ha en cada posició de l'array, sí que podem modificar l'objecte a través dels seus mètodes (per exemple, `o.setPantalla("OLED")`).
