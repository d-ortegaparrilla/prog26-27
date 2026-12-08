# Conceptes bàsics de la POO

## 1. Paradigma procedimental vs paradigma orientat a objectes

Un **paradigma de programació** és un model o estil per a construir programes.

* **Paradigma procedimental (o estructurat):** és el clàssic que s'havia utilitzat fins a l'arribada de la POO. Es defineix una sèrie de passos (instruccions i funcions) que s'executen un darrere de l'altre fins a completar una tasca concreta. Les dades i les funcions que les tracten estan separades.
* **Paradigma orientat a objectes (POO):** ens permet abstraure'ns un nivell més i construir sistemes de major complexitat d'una forma senzilla i organitzada, dividint el problema en subproblemes més simples. Aquesta divisió es fa en **objectes**, de manera que cada objecte funcione de forma totalment independent.

Un **objecte** és un element del programa que posseeix les seues pròpies dades i el seu propi funcionament. És a dir, un objecte està format per:

* **Dades** → anomenades **propietats**, **atributs** o **camps**.
* **Funcions** que és capaç de realitzar → anomenades **mètodes**.

Abans de poder utilitzar un objecte, cal definir la seua **classe**. La classe és la **definició d'un tipus d'objecte**: indica quines dades tindrà i com funcionarà. A partir de la classe podrem crear tants objectes com necessitem.

!!! example "Exemple: el joc del Parxís"
    Si volguérem programar el Parxís en Java, una classe seria la casella, una altra la fitxa, una altra el dau, etc.

    * Es definiria la classe **`Casella`** per a indicar les seues propietats i el seu funcionament, i després es crearien tants objectes casella com caselles tinga el tauler.
    * La classe **`Fitxa`** definiria les propietats de la fitxa (per exemple, el **color** i la **posició**) i el seu funcionament mitjançant mètodes (per exemple, **moure**, **menjar**, **comptar**...). Després es crearien tants objectes fitxa com fitxes tinga la partida.

---

## 2. Encapsulació

Una classe és una **encapsulació** perquè constitueix una **caixa negra** que tanca tant les dades que emmagatzema cada objecte com els mètodes que permeten manipular-les.

De fet, en Java no es poden definir variables ni funcions fora d'una classe: **no existeixen les variables globals**.

!!! example "Exemple d'encapsulació"
    Una classe `Compte` (compte bancari) disposa dels atributs privats `numCompte` i `saldo`, que no són accessibles des d'altres classes. L'única manera de modificar el saldo és a través dels mètodes que la pròpia classe ofereix (`ingressar()`, `retirar()`...), que poden comprovar, per exemple, que no es retira més diners dels que hi ha.

---

## 3. Abstracció (u ocultació)

Per mitjà de l'**abstracció** aconseguim no detindre'ns en els detalls concrets de les coses que no interessen en cada moment, sinó generalitzar i centrar-nos en els aspectes que ens permeten tindre una visió global del problema.

!!! example "Exemple d'abstracció"
    L'estudi d'un ordinador podem fer-lo a nivell de funcionament dels seus circuits electrònics, en termes de corrent, tensió, etc., o bé a nivell de transferència entre registres, centrant-nos en el flux d'informació entre les unitats que el componen (memòria, unitat aritmeticològica, unitat de control, registres...), sense importar-nos el comportament dels circuits electrònics que formen aquestes unitats.

Quan utilitzem un objecte `String` i cridem a `toUpperCase()`, estem aplicant l'abstracció: sabem **què** fa el mètode, però no ens cal saber **com** ho fa internament.

---

## 4. El concepte d'objecte

Un **objecte** és qualsevol entitat representable en un programa informàtic, bé siga física (una taula, un cotxe) o bé un concepte (una transferència, una matrícula). Tot objecte posseeix:

| Característica | Descripció | Exemple (un cotxe) |
| :--- | :--- | :--- |
| **Identitat** | Cada objecte és únic, encara que tinga els mateixos valors que un altre. No existeixen dos objectes iguals; el que sí pot existir són **dues referències al mateix objecte**. | El meu cotxe i el del veí són dos objectes diferents encara que siguen del mateix model i color. |
| **Estat** | Les condicions d'existència de l'objecte dins del programa, determinades pels valors dels seus atributs. L'estat pot canviar. | Aturat, en marxa, avariat, sense gasolina... |
| **Comportament** | Com respon l'objecte davant de les peticions (missatges) d'altres objectes. | Un objecte `Conductor` envia el missatge `arrancar()` a un cotxe. |

### 4.1 Els objectes es manegen per referències

En Java els objectes es manipulen sempre a través d'una **referència**: una variable que conté l'**adreça de memòria** on es troba l'objecte (ja ho vam veure amb els arrays i els `String` a la UT4).

* La referència permet consultar i canviar els atributs de l'objecte.
* Pot haver-hi **diverses referències al mateix objecte**: si una d'elles canvia l'estat de l'objecte, la resta (lògicament) veurà aquests canvis, perquè totes apunten al mateix lloc.

En canvi, els **tipus primitius** (`int`, `char`, `byte`, `short`, `long`, `float`, `double` i `boolean`) no utilitzen referències: la variable conté directament el valor. Tota la resta de tipus (incloent-hi els arrays i els `String`) són **objectes** i es manegen mitjançant referències.
