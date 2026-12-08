# La referència `this`

Quan es crida a un mètode d'instància, Java li passa automàticament un argument implícit que és una **referència a l'objecte invocat** (és a dir, l'objecte sobre el qual s'ha cridat el mètode). Aquesta referència s'anomena **`this`**.

---

## 1. Un exemple sense `this`

Per a comprendre-ho, considerem primer una classe `Potencia` que calcula el resultat d'elevar un nombre a una potència entera, sense utilitzar `this`:

=== "Fitxer: `Potencia.java`"

    ```java
    public class Potencia {
        private double b;
        private int e;
        private double valor;

        // Constructor amb paràmetres
        public Potencia(double base, int exp) {
            b = base;
            e = exp;
            valor = 1;
            for (int i = 0; i < exp; i++) {
                valor = valor * base;
            }
        }

        public double getBase()     { return b; }
        public int getExponent()    { return e; }
        public double getPotencia() { return valor; }
    }
    ```

=== "Fitxer: `PotenciaApp.java`"

    ```java
    void main() {
        Potencia x = new Potencia(4.0, 2);
        Potencia y = new Potencia(2.5, 1);
        Potencia z = new Potencia(2.7, 2);

        IO.println(x.getBase() + " elevat a " + x.getExponent() + " és igual a: " + x.getPotencia());
        IO.println(y.getBase() + " elevat a " + y.getExponent() + " és igual a: " + y.getPotencia());
        IO.println(z.getBase() + " elevat a " + z.getExponent() + " és igual a: " + z.getPotencia());
    }
    ```

Eixida:

```text
4.0 elevat a 2 és igual a: 16.0
2.5 elevat a 1 és igual a: 2.5
2.7 elevat a 2 és igual a: 7.290000000000001
```

Dins d'un mètode es pot accedir directament als altres membres de la classe sense indicar cap objecte. Per tant, dins de `getPotencia()`, la instrucció `return valor;` vol dir que es retornarà el `valor` associat a l'objecte invocat. Però la mateixa instrucció també es pot escriure així:

```java
return this.valor;
```

Ací, `this` fa referència a l'objecte sobre el qual s'ha cridat `getPotencia()`. Per tant, `this.valor` és el `valor` d'aquest objecte. Si s'invoca `x.getPotencia()`, `this` es refereix a `x`; si s'invoca `y.getPotencia()`, `this` es refereix a `y`. Escriure la instrucció sense `this` és només una abreviatura.

---

## 2. Ús 1: diferenciar atributs i paràmetres amb el mateix nom

La sintaxi de Java permet que el **nom d'un paràmetre o d'una variable local siga el mateix que el d'un atribut**. En aquest cas, el paràmetre **oculta** l'atribut: dins del mètode, el nom fa referència al paràmetre. Per a "descobrir" l'atribut cal utilitzar `this`.

Vegem tota la classe `Potencia` escrita utilitzant `this`:

```java
public class Potencia {
    private double b;
    private int e;
    private double valor;

    public Potencia(double b, int e) { // constructor amb paràmetres
        this.b = b;       // atribut b = paràmetre b
        this.e = e;       // atribut e = paràmetre e
        this.valor = 1;
        for (int i = 0; i < e; i++) {
            this.valor = this.valor * b;
        }
    }

    public double getPotencia() {
        return this.valor;
    }
}
```

En aquesta versió, els noms dels paràmetres coincideixen amb els dels atributs i, per tant, els oculten. Per això `this` s'utilitza per a "descobrir" els atributs: `this.b` és l'atribut i `b` és el paràmetre.

!!! danger "Error molt freqüent"
    Si oblidem `this` i escrivim `b = b;`, estem assignant el paràmetre a si mateix: l'atribut es queda amb el seu valor per defecte (`0.0`). El compilador no dona cap error, però el programa no funciona com esperem.

Aquesta és la forma **habitual** d'escriure constructors i *setters* en Java: els paràmetres porten el mateix nom que els atributs i s'utilitza `this` per a distingir-los.

---

## 3. Ús 2: encadenar constructors amb `this(...)`

Quan una classe té diversos constructors sobrecarregats, és habitual que un constructor cride a un altre per a no repetir codi. Això es fa amb **`this(arguments)`**, que invoca un altre constructor de la mateixa classe:

```java
public class Fitxa {
    private int casella;
    private String color;

    public Fitxa(int casella, String color) {
        this.casella = casella;
        this.color = color;
    }

    public Fitxa(String color) {
        this(1, color);     // Crida al constructor de dos paràmetres
    }

    public Fitxa() {
        this("groc");       // Crida al constructor d'un paràmetre
    }
}
```

```java
Fitxa f1 = new Fitxa(5, "roig"); // casella 5, color roig
Fitxa f2 = new Fitxa("blau");    // casella 1, color blau
Fitxa f3 = new Fitxa();          // casella 1, color groc
```

!!! warning "Regla"
    La crida `this(...)` ha de ser **la primera instrucció** del constructor.

---

## 4. Ús 3: passar l'objecte actual com a argument

`this` també serveix per a passar l'objecte actual a un altre mètode, o per a retornar-lo:

```java
public class Fitxa {
    private int casella;
    // ...

    public boolean estaDavantDe(Fitxa altra) {
        return this.casella > altra.casella;
    }
}
```

La referència `this` té altres usos que anirem veient en les unitats següents.

!!! note "`this` i `static`"
    Com que `this` representa l'objecte sobre el qual s'ha invocat el mètode, **no es pot utilitzar dins d'un mètode `static`**, ja que aquests mètodes no s'invoquen sobre cap objecte.
