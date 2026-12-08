# Mètodes getters i setters

Quan volem permetre que des de fora de la classe es puga consultar o modificar un atribut **privat**, ho hem de fer a través de mètodes: els **getters** (lectura) i els **setters** (escriptura).

Existeix la convenció de nomenar aquests mètodes amb els prefixos **`get`** i **`set`** seguits del nom de l'atribut amb la primera lletra en majúscula. En general, és una bona idea seguir les convencions adoptades per una comunitat; en aquest cas, utilitzar getters i setters per a accedir als atributs privats.

```java
public class Automobil {
    private String marca;

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }
}
```

![Relació dels getters i setters amb l'atribut corresponent](images/getters_setters.png){ style="display: block; margin: 1.5em auto; max-width: 350px; width: 100%; border-radius: 4px;" }

| Mètode | Prototip habitual | Funció |
| :--- | :--- | :--- |
| **Getter** | `public Tipus getAtribut()` | Retorna el valor de l'atribut. No té paràmetres. |
| **Setter** | `public void setAtribut(Tipus atribut)` | Rep el nou valor i l'assigna a l'atribut (normalment amb `this`). |

!!! note "Atributs `boolean`"
    Per als atributs de tipus `boolean`, el getter se sol anomenar amb el prefix **`is`** en lloc de `get`: per exemple, `isActiu()` per a l'atribut `actiu`.

---

## 1. Per què no fer públics els atributs?

Podria semblar que escriure un getter i un setter que només llegeixen i escriuen l'atribut és el mateix que fer-lo públic. No és així:

* **Validació:** el setter pot comprovar que el nou valor és vàlid abans d'assignar-lo (recordeu el `setEdat` de l'apartat de [modificadors d'accés](modificadors_acces.md)).
* **Control de l'accés:** podem oferir només el getter (atribut de **només lectura**) o no oferir-ne cap.
* **Llibertat per a canviar la implementació:** si demà canviem com es guarda internament la dada, el codi que utilitza la classe no s'ha de modificar mentre els getters i setters mantinguen el mateix prototip.

---

## 2. Exemple complet: la classe `Persona`

=== "Fitxer: `Persona.java`"

    ```java
    public class Persona {
        private String nom;
        private int edat;
        private final String dni;   // no canviarà mai: només getter

        public Persona(String nom, int edat, String dni) {
            this.nom = nom;
            setEdat(edat);          // reutilitzem la validació del setter
            this.dni = dni;
        }

        public String getNom() {
            return nom;
        }

        public void setNom(String nom) {
            this.nom = nom;
        }

        public int getEdat() {
            return edat;
        }

        public void setEdat(int edat) {
            if (edat > 0) {
                this.edat = edat;
            } else {
                this.edat = 0;
            }
        }

        public String getDni() {
            return dni;
        }

        public boolean isMajorEdat() {
            return edat >= 18;
        }
    }
    ```

=== "Fitxer: `Principal.java`"

    ```java
    void main() {
        Persona p = new Persona("Javier", 20, "12345678Z");

        p.setEdat(-5);                     // valor no vàlid: es guarda 0
        IO.println(p.getNom() + " té " + p.getEdat() + " anys");

        p.setEdat(19);
        IO.println("Major d'edat? " + p.isMajorEdat()); // true

        // p.edat = 30;         // ERROR: edat és private
        // p.setDni("0000");    // ERROR: no existeix aquest mètode
    }
    ```

!!! tip "Generació automàtica amb l'IDE"
    IntelliJ IDEA pot generar automàticament constructors, getters i setters: menú **Code → Generate...** (o `Alt + Insert`). Això sí, sempre cal revisar el codi generat i afegir les validacions que calga.
