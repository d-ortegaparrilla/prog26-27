# Paràmetres i àmbit de les variables

A la UT3 vam estudiar l'[àmbit de les variables](../UT3/ambit_variables.md) i el [pas de paràmetres](../UT3/pas_parametres.md) en funcions estàtiques. Ara que treballem amb classes i objectes, apareix un nou tipus de variable (els **atributs**) i un nou tipus de paràmetre (els **objectes**).

---

## 1. Paràmetres actuals i formals

* **Paràmetres actuals (arguments):** són els que apareixen en la **crida** a un mètode. Contenen els valors que es passen al mètode. Un paràmetre actual pot ser una variable, un objecte, un valor literal, una expressió...

    ```java
    int x = 3;
    fitxa1.avancar(x);
    ```

* **Paràmetres formals:** són els que apareixen en la **capçalera** del mètode. Reben els valors que s'envien en la crida i s'utilitzen com a variables locals dins del mètode.

    ```java
    public void avancar(int n) {
        casella += n;
    }
    ```

Els paràmetres actuals i els formals han de coincidir en **nombre, ordre i tipus**. Si el tipus d'un paràmetre actual no coincideix amb el del formal corresponent, Java el convertirà automàticament sempre que es tracte de tipus compatibles (per exemple, de `int` a `double`). Si la conversió no és possible, el compilador donarà un error.

Si el mètode retorna un valor, la crida pot formar part d'una expressió que aprofite el valor retornat:

```java
IO.println("El jugador 1 es troba en la casella " + fitxa1.casellaActual());
```

---

## 2. Pas d'objectes com a paràmetres

Com vam veure a la UT3, **en Java tots els paràmetres es passen per valor (per còpia)**. La diferència està en **què** es copia:

* Si el paràmetre és d'un **tipus primitiu**, es copia el **valor**. Les modificacions dins del mètode no afecten la variable original.
* Si el paràmetre és un **objecte**, el que es copia és la **referència** (l'adreça de memòria). Per tant, el paràmetre formal i la variable original **apunten al mateix objecte**: si el mètode modifica l'estat de l'objecte, el canvi es veu des de fora.

=== "Fitxer: `Compte.java`"

    ```java
    public class Compte {
        private double saldo;

        public Compte(double saldo) {
            this.saldo = saldo;
        }

        public void ingressar(double quantitat) {
            saldo += quantitat;
        }

        public double getSaldo() {
            return saldo;
        }
    }
    ```

=== "Fitxer: `Principal.java`"

    ```java
    // Rep una còpia del valor primitiu
    void dobla(double x) {
        x = x * 2;
    }

    // Rep una còpia de la referència: apunta al MATEIX objecte
    void bonifica(Compte c) {
        c.ingressar(100);
    }

    // Reassigna la còpia de la referència a un objecte nou
    void substitueix(Compte c) {
        c = new Compte(0);
    }

    void main() {
        double quantitat = 50;
        dobla(quantitat);
        IO.println(quantitat);         // 50.0 → no canvia

        Compte compte = new Compte(500);
        bonifica(compte);
        IO.println(compte.getSaldo()); // 600.0 → l'objecte SÍ ha canviat

        substitueix(compte);
        IO.println(compte.getSaldo()); // 600.0 → la referència original no canvia
    }
    ```

!!! important "Resum"
    * Un mètode **pot modificar l'estat** d'un objecte que rep com a paràmetre (cridant als seus mètodes o canviant els seus atributs).
    * Un mètode **no pot fer que la variable original apunte a un altre objecte**: si reassigna el paràmetre (`c = new Compte(0)`), només canvia la seua còpia local de la referència.

!!! note "Objectes immutables"
    Els objectes de classes **immutables** com `String`, `Integer` o `Double` no tenen cap mètode que modifique el seu estat. Per això, encara que es passe una còpia de la referència, el mètode mai no podrà alterar l'objecte original i el comportament és, a la pràctica, igual que el dels tipus primitius.

---

## 3. Àmbit de les variables

L'**àmbit** o abast d'una variable és la zona del programa on la variable és accessible. L'àmbit el determina el lloc on es declara la variable. En una classe Java podem distingir:

* **Atributs** (variables membre de la classe)
* **Variables locals**
* **Variables de bloc**

![Àmbit dels atributs, variables locals i variables de bloc](images/ambit_variables.png){ style="display: block; margin: 1.5em auto; max-width: 850px; width: 100%; border-radius: 4px;" }

### 3.1 Atributs o variables membre

Són les declarades **dins d'una classe i fora de qualsevol mètode**. Encara que se solen declarar al principi de la classe, es poden declarar en qualsevol lloc sempre que siga fora d'un mètode.

* Són accessibles des de **qualsevol mètode** de la classe.
* Existeixen mentre existeix l'objecte (o la classe, si són `static`).
* Es poden inicialitzar en la declaració. Si no se'ls assigna cap valor, prenen un **valor per defecte**: `0` per als numèrics, `'\0'` per als `char`, `false` per als `boolean` i `null` per als `String` i la resta de referències.

### 3.2 Variables locals

Són les declarades **dins d'un mètode**.

* El seu àmbit comença en el punt on es declaren i acaba al final del mètode. No són visibles des d'altres mètodes.
* Mètodes diferents poden tindre variables amb el mateix nom: són variables diferents.
* Es creen en declarar-se i es destrueixen quan acaba l'execució del mètode.
* **No tenen valor inicial per defecte**: el programador ha d'assignar-los un valor abans d'utilitzar-les (si no, el compilador dona error).
* Els **paràmetres formals** també són variables locals del mètode.

!!! warning "Ocultació d'atributs"
    Si es declara una variable local (o un paràmetre) amb el **mateix nom que un atribut**, la variable local **oculta** l'atribut: dins del seu àmbit, el nom fa referència a la variable local. Per a accedir a l'atribut cal utilitzar [`this`](referencia_this.md).

    ```java
    public class Fitxa {
        private int casella = 1;

        public void prova() {
            int casella = 50;              // variable local que oculta l'atribut
            IO.println(casella);           // 50  → variable local
            IO.println(this.casella);      // 1   → atribut
        }
    }
    ```

### 3.3 Variables de bloc

Són les declarades **dins d'un bloc d'instruccions** delimitat per claus `{ }` (un `if`, un `for`, un `while`...).

* El seu àmbit comença en el punt on es declaren i acaba al final del bloc. No són visibles fora d'ell.
* Blocs diferents poden contindre variables amb el mateix nom.
* Si un bloc en conté un altre, en el bloc interior **no** es pot declarar una variable amb el mateix nom que una del bloc exterior (ni que una variable local del mètode).
* No tenen valor inicial per defecte.

Un exemple típic és la variable de control d'un `for`:

```java
for (int i = 1; i <= 20; i += 2) {
    IO.println(i);
}
// IO.println(i); // ERROR de compilació: i no existeix fora del for
```

Exemple de solapament de variables locals i de bloc que provoca un error de compilació:

```java
public static int sumaQuadrats(int n) {
    int suma = 0;
    for (int i = 1; i <= n; i++) {
        int n = i * i; // ERROR: n ja està declarada (és un paràmetre)
        suma = suma + n;
    }
    return suma;
}
```

### 3.4 Resum

| Tipus de variable | On es declara | Àmbit | Valor per defecte |
| :--- | :--- | :--- | :---: |
| **Atribut** | Dins de la classe, fora dels mètodes | Tota la classe | Sí |
| **Variable local** | Dins d'un mètode (inclou paràmetres) | Des de la declaració fins al final del mètode | No |
| **Variable de bloc** | Dins d'un bloc `{ }` | Des de la declaració fins al final del bloc | No |
