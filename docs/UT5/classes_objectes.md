# Classes i objectes

## 1. La classe

La **classe** és la unitat fonamental de programació en Java. Un programa orientat a objectes està format per un conjunt de classes.

La classe és la **plantilla** o el **motle** per a fer objectes: defineix una sèrie d'objectes amb propietats (**atributs**), comportaments (**operacions** o **mètodes**) i semàntica comuns. A través de les classes s'obtenen els objectes en si.

La definició d'una classe inclou:

* **Atributs:** les dades membre de la classe, també anomenats **camps**. Poden ser públics (accessibles des d'altres classes), privats (només accessibles des de la pròpia classe), etc. És a dir, poden tindre diferents **modificadors d'accés**.
* **Mètodes:** les funcions membre de la classe. Són les accions (o operacions) que poden realitzar els objectes. També poden tindre diferents modificadors d'accés.
* **Codi d'inicialització:** per a crear un objecte normalment cal fer unes operacions prèvies. Aquest codi és el que es coneix com a **constructor** de la classe.
* **Altres classes:** dins d'una classe se'n poden definir d'altres (**classes internes**).

Els atributs es troben en la zona més interna, oculta als usuaris de l'objecte. L'accés a aquesta zona es fa a través dels mètodes, que reben els **missatges** que envien altres objectes:

![Zona pública i zona privada d'una classe](images/zona_publica_privada.png){ style="display: block; margin: 1.5em auto; max-width: 650px; width: 100%; border-radius: 4px;" }

### 1.1 Representació UML

L'**UML** (*Unified Modeling Language*) és un llenguatge gràfic estàndard per a modelar programari. En UML una classe es representa amb un rectangle dividit en tres parts: el **nom** de la classe, els seus **atributs** i els seus **mètodes**.

![Classe en notació UML](images/uml_classe.png){ style="display: block; margin: 1.5em auto; max-width: 250px; width: 100%; border-radius: 4px;" }

### 1.2 Sintaxi general

El format general per a definir una classe en Java és:

```java
[accés] class NomDeClasse {
    [accés] [static] tipus atribut1;
    [accés] [static] tipus atribut2;
    [accés] [static] tipus atribut3;
    ...
    [accés] [static] tipus metode1(llistaDArguments) {
        ...codi del mètode...
    }
    ...
}
```

* Els elements entre claudàtors `[ ]` són opcionals.
* Recordeu les convencions que ja coneixem de la UT3: el nom de la classe en **PascalCase** i el fitxer amb el mateix nom i extensió `.java` (la classe `Noria` es guarda a `Noria.java`).
* La paraula opcional **`static`** fa que l'atribut o el mètode pertanya a la **classe** i no a cada objecte. Els membres així definits s'anomenen **atributs de classe** i **mètodes de classe**. Fins ara tots els mètodes que hem escrit eren `static`; en aquesta unitat aprendrem a escriure mètodes **no estàtics** (o **d'instància**) i veurem els membres `static` amb detall a l'apartat [Membres static](membres_static.md).

### 1.3 Exemple: la classe `Noria`

Vegem un exemple de definició d'una classe amb atributs i mètodes no estàtics:

```java
class Noria {
    double radi;

    void girar(int velocitat) {
        // ... definició del mètode
    }

    void parar() {
        // ... definició del mètode
    }
}
```

I la seua representació UML:

![Classe Noria en notació UML](images/uml_noria.png){ style="display: block; margin: 1.5em auto; max-width: 250px; width: 100%; border-radius: 4px;" }

---

## 2. Els objectes

Els objectes s'anomenen també **instàncies de classe**. Són un element concret de la classe (en l'exemple del Parxís, una fitxa en concret).

Un objecte es crea utilitzant l'anomenat **constructor** de la classe, que és el mètode que permet iniciar l'objecte. L'objecte es representa mitjançant una **variable referència**, que conté l'adreça de memòria de l'objecte.

!!! note "Referències i punters"
    A diferència de llenguatges com C/C++, en Java no es treballa amb punters que puguem veure i manejar directament. Però hem de saber que **totes les referències a un objecte són, de fet, punters**: variables que contenen l'adreça de memòria de l'objecte que representen.

### 2.1 Accés als atributs

Per a accedir als atributs d'un objecte s'utilitza l'**operador punt**:

```java
objecte.atribut
```

Per exemple:

```java
miNoria.radi = 60.0;
```

Si no se'ls assigna cap valor, els atributs prenen un **valor inicial per defecte**:

| Tipus de l'atribut | Valor per defecte |
| :--- | :--- |
| Numèrics (`int`, `double`, `long`...) | `0` / `0.0` |
| `char` | `'\0'` (caràcter nul) |
| `boolean` | `false` |
| `String` i la resta de referències a objectes | `null` |

També es pot assignar un valor inicial en la declaració de l'atribut, encara que el més habitual és fer-ho en el constructor. **El valor dels atributs en cada moment determina l'estat de l'objecte.**

### 2.2 Ús dels mètodes

Els mètodes s'utilitzen de la mateixa manera que els atributs, amb l'operador punt, però **sempre porten parèntesis**, dins dels quals van els valors necessaris per a l'execució del mètode (els **arguments**):

```java
miNoria.girar(5);
miNoria.parar();
```

Una classe pot contindre zero o més mètodes. Els mètodes defineixen el **comportament** dels objectes de la classe i, a través d'ells, s'accedeix a les dades. Des del punt de vista de la POO, el conjunt de mètodes d'una classe es correspon amb el **conjunt de missatges** als quals poden respondre els objectes d'aquesta classe. Aquest conjunt de mètodes s'anomena **interfície** de la classe.

---

## 3. Creació d'objectes

Una vegada definida la classe, ja podem utilitzar objectes d'aquesta classe. Normalment hi ha dos passos: la **declaració** i la **instanciació**.

### 3.1 Declaració d'un objecte

La declaració consisteix a indicar que s'utilitzarà un objecte d'una classe determinada. Es fa igual que quan es declara una variable de tipus primitiu, però el que es crea és la **referència** a l'objecte:

```java
Noria noriaDeLondres;
```

Això declara `noriaDeLondres` com una referència a un objecte de tipus `Noria` (se suposa que prèviament s'ha definit la classe `Noria`). La missió de la referència és emmagatzemar l'adreça de memòria de l'objecte, però en aquest moment encara no apunta a cap objecte: conté el valor **`null`**.

### 3.2 Instanciació d'un objecte

Mitjançant la **instanciació** es reserva un bloc de memòria (a l'Heap) per a emmagatzemar tots els atributs de l'objecte. S'utilitza l'operador **`new`**, que reserva la memòria necessària i retorna l'adreça on comença el bloc assignat:

```java
noriaDeLondres = new Noria();
```

En fer aquesta operació es reserva la memòria i s'inicialitza l'objecte mitjançant el seu **constructor** (més endavant veurem com definir-lo).

!!! info "Els mètodes no es copien en cada objecte"
    En instanciar un objecte **només es reserva memòria per als seus atributs**. Els mètodes no es guarden en cada objecte, ja que són els mateixos per a tots: els comparteixen tots els objectes de la classe.

Normalment la declaració i la instanciació es fan en una única línia:

```java
Noria noriaDeLondres = new Noria();
```

En UML un objecte es representa amb un rectangle amb el nom de l'objecte i el de la classe, subratllats:

![Objecte noriaDeLondres de la classe Noria en notació UML](images/uml_objecte.png){ style="display: block; margin: 1.5em auto; max-width: 280px; width: 100%; border-radius: 4px;" }

### 3.3 Exemple complet

=== "Fitxer: `Noria.java`"

    ```java
    public class Noria {
        double radi;
        int velocitat;

        void girar(int v) {
            velocitat = v;
        }

        void parar() {
            velocitat = 0;
        }
    }
    ```

=== "Fitxer: `Principal.java`"

    ```java
    void main() {
        Noria londres = new Noria();   // Primer objecte
        Noria viena = new Noria();     // Segon objecte, independent del primer

        londres.radi = 67.5;
        viena.radi = 30.5;

        londres.girar(5);

        IO.println("London Eye: radi " + londres.radi + ", velocitat " + londres.velocitat);
        IO.println("Riesenrad:  radi " + viena.radi + ", velocitat " + viena.velocitat);
    }
    ```

Eixida:

```text
London Eye: radi 67.5, velocitat 5
Riesenrad:  radi 30.5, velocitat 0
```

Cada objecte té **la seua pròpia còpia dels atributs**: girar la nòria de Londres no afecta la de Viena.

---

## 4. Assignació de referències i recol·lector de fem

Podem crear tants objectes com siguen necessaris:

```java
Noria p = new Noria();
Noria q = new Noria(); // Crea un altre objecte
```

En una assignació del tipus:

```java
q = p;
```

**no es copien els valors dels atributs**, sinó que es copia l'adreça. El resultat és una **única instància apuntada per dues referències** diferents. Qualsevol canvi fet a través de `q` es veurà també a través de `p`:

```java
q = p;
q.radi = 100;
IO.println(p.radi); // Mostra 100.0
```

L'objecte que referenciava prèviament `q` es queda sense cap referència i, per tant, és **inaccessible**. El **recol·lector de fem** (*garbage collector*) de Java elimina automàticament de la memòria els objectes quan detecta que ja no es poden utilitzar (quan deixen de estar referenciats).

!!! warning "Comparar objectes amb `==`"
    Igual que passava amb els `String`, l'operador `==` aplicat a dues referències compara si apunten **al mateix objecte** (mateixa adreça), no si els seus atributs tenen els mateixos valors.

### 4.1 Destrucció d'objectes

En Java no hi ha una instrucció per a destruir objectes (com el `delete` de C++). El **recol·lector de fem** s'encarrega de gestionar els objectes que es deixen d'utilitzar i d'eliminar-los de la memòria quan ho considera oportú.

Podem fer que un objecte quede sense referència assignant `null` a la variable:

```java
londres = null;
```

Però això no allibera la memòria immediatament: passarà un cert temps, impredictible, fins que el recol·lector la buide.

!!! danger "`NullPointerException`"
    Si intentem accedir a un atribut o a un mètode a través d'una referència que val `null`, el programa s'aturarà amb l'error `NullPointerException`:
    ```java
    Noria n = null;
    n.girar(3); // ERROR en temps d'execució: NullPointerException
    ```
