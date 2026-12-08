# Modificadors d'accés

El concepte de classe inclou la idea d'**ocultació de les dades**, que bàsicament consisteix en el fet que no es pot accedir a les dades directament (zona privada), sinó que cal fer-ho a través dels mètodes de la classe (zona pública).

D'aquesta manera s'aconsegueixen dos objectius importants:

* Que l'usuari de la classe no tinga accés directe a l'estructura interna de la classe, i no puga generar codi que depenga de com estan organitzades les dades.
* Que, si en un moment donat alterem l'estructura interna de la classe, el codi dels usuaris de la classe no haja de ser modificat.

---

## 1. Els quatre nivells d'accés

El **modificador** o **especificador d'accés** és una paraula que precedeix la declaració d'una classe, d'un mètode o d'un atribut. S'utilitza per a definir el nivell d'ocultació o **visibilitat** dels membres de la classe (atributs i mètodes) i de la pròpia classe.

Hi ha tres paraules reservades: **`public`**, **`protected`** i **`private`**. Una quarta possibilitat és no escriure cap d'elles; en aquest cas es diu que s'ha utilitzat el modificador **per defecte** o ***package-private***.

Referits, per exemple, a un mètode, els modificadors poden fer que siga visible:

* només per a la pròpia classe → **`private`**
* per a totes les classes del mateix paquet → **sense modificador** (*package-private*)
* per a les classes del mateix paquet i per a les subclasses (herència) → **`protected`**
* per a qualsevol classe → **`public`**

Els modificadors d'accés, ordenats de menor a major visibilitat, són:

![Taula de modificadors d'accés](images/taula_modificadors.png){ style="display: block; margin: 1.5em auto; max-width: 750px; width: 100%; border-radius: 4px;" }

Altres formes de representar la visibilitat de cada modificador:

![Capes de visibilitat dels modificadors d'accés](images/visibilitat_capes.png){ style="display: block; margin: 1.5em auto; max-width: 320px; width: 100%; border-radius: 4px;" }

![Taula de visibilitat segons la zona](images/taula_visibilitat.png){ style="display: block; margin: 1.5em auto; max-width: 650px; width: 100%; border-radius: 4px;" }

!!! info "Paquets"
    Un **paquet** (*package*) conté un conjunt de classes relacionades entre si, com si fora una carpeta. Dins d'un paquet no hi pot haver dues classes amb el mateix nom. Mentre totes les nostres classes estiguen en la mateixa carpeta del projecte, formaran part del mateix paquet.

!!! note "`protected` i l'herència"
    El modificador `protected` té sentit quan treballem amb **herència** (classes que deriven d'altres classes), que estudiarem a la UT6. De moment utilitzarem principalment `private` i `public`.

---

## 2. `private` i l'encapsulació

L'ús del modificador **`private`** serveix per a implementar una de les característiques de la programació orientada a objectes: l'**ocultació de la informació** o **encapsulació**.

Declarar un atribut com a **públic** no respecta aquest principi. Declarant-los com a **privats**, no es té accés directe als atributs de l'objecte fora del codi de la seua classe, i només s'hi pot accedir de manera indirecta a través dels mètodes que proporcione la pròpia classe.

Suposem una classe `Persona` amb els atributs privats `nom` i `edat`:

```java
Persona p = new Persona();
```

crea un objecte de la classe `Persona` i assigna la seua adreça a la variable `p`. Per a donar valors als atributs de `p` ho hem de fer a través dels seus mètodes, ja que `nom` i `edat` s'han definit com a `private`:

```java
// Mètodes setters
p.setNom("Javier");
p.setEdat(20);
```

Si intentem fer alguna cosa així:

```java
p.edat = 20; // ERROR de compilació
```

el compilador ens avisarà de l'error (`edat has private access in Persona`), ja que estem intentant accedir directament a un atribut privat.

### 2.1 Avantatge: garantir la consistència de les dades

Un dels avantatges pràctics d'obligar a utilitzar un mètode per a modificar el valor d'un atribut és **assegurar la consistència** de l'operació. Per exemple, el mètode `setEdat` de la classe `Persona` el podem escriure per a evitar que s'assignen valors no permesos a l'atribut `edat`:

```java
public void setEdat(int ed) { // mètode setter
    if (ed > 0) {
        edat = ed;
    } else {
        edat = 0;
    }
}
```

Amb aquest mètode, una instrucció `p.setEdat(-20);` assegura que no s'assignarà a `edat` un valor no vàlid. Si l'atribut `edat` fora públic, podríem escriure `p.edat = -20;` i l'objecte quedaria en un estat incoherent.

---

## 3. Modificadors en els atributs

Quan es defineixen els atributs d'una classe s'ha d'indicar el seu tipus (`String`, `int`, `double`, `char`...) i, opcionalment, el modificador d'accés:

```java
class Persona {
    public String nom;          // S'hi pot accedir des de qualsevol classe
    private String contrasenya; // Només s'hi pot accedir des de la classe Persona

    // Hi accedeixen tant aquesta classe com les seues descendents (i el paquet)
    protected String adreca;
}
```

!!! tip "Bona pràctica"
    Per regla general, els atributs d'una classe solen ser **privats** (o protegits), llevat que es tracte d'un **valor constant**, cas en el qual es poden declarar públics (per exemple, `public static final double PI = 3.1416;`).

En UML el modificador d'accés s'indica amb un símbol davant del nom de l'atribut o mètode:

| Símbol UML | Modificador |
| :---: | :--- |
| `+` | `public` |
| `#` | `protected` |
| `-` | `private` |
| `~` (o res) | *package-private* |

![La classe Persona en UML](images/uml_persona.png){ style="display: block; margin: 1.5em auto; max-width: 250px; width: 100%; border-radius: 4px;" }
