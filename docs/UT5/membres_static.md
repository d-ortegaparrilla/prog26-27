# Membres `static`: atributs i mètodes de classe

Fins ara hem vist que cal crear objectes per a poder utilitzar els atributs i els mètodes d'una classe. Però això no és necessari si el membre (atribut o mètode) es declara precedit de la paraula reservada **`static`**. En aquest cas, el membre pertany a la **classe** i es pot utilitzar sense crear cap objecte, posant el **nom de la classe** davant, com si fora un objecte.

Ja ho vam fer a la UT3 amb les funcions de `Geometria`, `Math` o `Integer`. Ara veurem com conviuen els membres `static` amb els membres d'instància dins d'una mateixa classe.

---

## 1. Atributs d'instància i atributs de classe

| | Atributs d'instància | Atributs de classe |
| :--- | :--- | :--- |
| **Declaració** | Sense `static` | Amb `static` |
| **També anomenats** | Atributs dinàmics | Atributs estàtics |
| **Còpies en memòria** | **Una per cada objecte**: cada objecte té els seus propis valors. | **Una única còpia**, compartida per tots els objectes de la classe. |
| **Existència** | Existeixen quan es crea l'objecte. | Existeixen encara que no s'haja creat cap objecte. |
| **Accés** | `objecte.atribut` | `NomClasse.atribut` |

Un atribut de classe no és específic de cap objecte: el podem considerar com una **variable global a la qual tenen accés tots els objectes** de la classe.

Per exemple, en la classe `Noria` podem afegir un atribut `comptadorNories` que indique quants objectes de la classe s'han creat. Seria un atribut de classe, ja que no és un valor propi de cada nòria:

```java
static int comptadorNories;
```

Cada vegada que es crea una nòria podem incrementar-ne el valor:

```java
Noria.comptadorNories++;
```

Si, a més, el declarem `private`:

```java
private static int comptadorNories;
```

només s'hi podrà accedir a través d'un mètode.

---

## 2. Mètodes d'instància i mètodes de classe

* **Mètodes d'instància:** són tots els mètodes **sense `static`**. Operen sobre els atributs d'instància de l'objecte, però també tenen accés als atributs estàtics. Es criden sobre un objecte:

    ```java
    objecte.metode(arguments);
    miNoria.girar(5);
    ```

    Totes les instàncies d'una classe comparteixen la mateixa implementació d'un mètode d'instància. Dins del mètode, el nom d'un atribut d'instància fa referència a l'atribut de l'objecte concret que ha fet la crida.

* **Mètodes de classe:** són els mètodes declarats **`static`**. Només tenen accés directe als **atributs i mètodes estàtics** de la classe. No cal instanciar cap objecte per a utilitzar-los:

    ```java
    NomClasse.metode(arguments);
    ```

Per exemple, per a la classe `Noria` podem escriure un mètode estàtic que retorne el comptador de nòries:

```java
public static int getComptadorNories() {
    return comptadorNories;
}
```

I per a invocar-lo:

```java
Noria.getComptadorNories();
```

L'API de Java proporciona moltes classes amb mètodes estàtics, com els de la classe `Math`: `Math.sqrt()`, `Math.pow()`, etc. Un altre exemple:

```java
public class Calculadora {
    public static int factorial(int n) {
        int fact = 1;
        while (n > 1) {
            fact *= n;
            n--;
        }
        return fact;
    }
}
```

```java
void main() {
    IO.println(Calculadora.factorial(5)); // Mostra 120
}
```

En aquest exemple no ha fet falta crear cap objecte per a calcular el factorial.

---

## 3. Funcionament en memòria

Una classe pot tindre alhora atributs i mètodes estàtics i atributs i mètodes dinàmics (normals):

![Diagrama de funcionament dels mètodes i atributs static](images/diagrama_static.png){ style="display: block; margin: 1.5em auto; max-width: 520px; width: 100%; border-radius: 4px;" }

Cada vegada que es crea un objecte amb `new`, s'emmagatzema en memòria amb **la seua pròpia còpia dels atributs dinàmics**. En canvi, els atributs estàtics **no gasten memòria per cada objecte creat**: s'emmagatzemen una sola vegada, en carregar la classe, i són els mateixos per a tots els objectes.

!!! warning "Un mètode estàtic no pot accedir directament a membres d'instància"
    Un mètode `static` no s'invoca sobre cap objecte, per tant no sap de quin objecte hauria d'agafar els atributs d'instància. Per això **no pot accedir a atributs ni mètodes d'instància** (ni utilitzar `this`) si no és a través d'una referència a un objecte concret.

    ```java
    public class Noria {
        private double radi;
        private static int comptadorNories;

        public static void mostra() {
            IO.println(comptadorNories); // Correcte: atribut static
            // IO.println(radi);         // ERROR: radi és d'instància
        }
    }
    ```

---

## 4. Quan utilitzar `static`?

* Utilitzarem atributs i mètodes **estàtics** quan el valor o el resultat siga **el mateix per a tots els objectes**.
* Utilitzarem atributs i mètodes **d'instància** quan el valor o el resultat **depenga de cada objecte**.

!!! example "Exemple"
    En una classe que represente avions, l'**altura** seria un atribut d'instància (cada avió té la seua), mentre que el **nombre total d'avions** creats seria un atribut estàtic (és el mateix per a tots els avions).

Exemple complet amb la classe `Noria`, que compta automàticament les nòries creades des del constructor:

=== "Fitxer: `Noria.java`"

    ```java
    public class Noria {
        private double radi;                  // atribut d'instància
        private static int comptadorNories;   // atribut de classe

        public Noria(double radi) {
            this.radi = radi;
            comptadorNories++;                // es comparteix entre tots els objectes
        }

        public double getRadi() {
            return radi;
        }

        public static int getComptadorNories() {
            return comptadorNories;
        }
    }
    ```

=== "Fitxer: `Principal.java`"

    ```java
    void main() {
        IO.println("Nòries: " + Noria.getComptadorNories()); // 0

        Noria londres = new Noria(67.5);
        Noria viena = new Noria(30.5);

        IO.println("Nòries: " + Noria.getComptadorNories()); // 2
        IO.println("Radi de Londres: " + londres.getRadi());  // 67.5
    }
    ```

---

## 5. El mètode `main`

Un exemple de mètode estàtic és el **`main`** clàssic. Quan s'executa una classe que té `main`, encara no existeix cap objecte per a invocar-lo, per això ha de ser `static`. El seu prototip clàssic és:

```java
public class Aplicacio {
    public static void main(String[] args) {
        // ... instruccions executables ...
    }
}
```

La presència d'aquest mètode dins d'una classe indica que la classe és **executable**. Com que és estàtic, des de `main` no es poden utilitzar directament els atributs ni els mètodes d'instància de la classe: cal crear primer un objecte.

L'argument de `main` és un **array de `String`**, on cada element és un paràmetre enviat per l'usuari des de la línia d'ordres. Aquest argument s'anomena habitualment **`args`**. Si s'executa el programa amb:

```bash
java Aplicacio u dos
```

el mètode `main` rep un array amb dos elements: `args[0]` és la cadena `"u"` i `args[1]` és la cadena `"dos"`.

!!! info "`main` en els fitxers compactes"
    En els fitxers compactes que estem utilitzant (Java 25), podem escriure simplement `void main()`, sense `public`, sense `static` i sense `String[] args`. Java crea internament una classe i un objecte d'aquesta classe per a executar-lo. Si necessitem els arguments de la línia d'ordres, podem declarar `void main(String[] args)`.
