# Introducció

Fins ara hem resolt els problemes seguint el paradigma de la **programació estructurada i modular**: el programa és una seqüència d'instruccions que s'executen una darrere de l'altra i, quan el codi creix, el dividim en funcions que agrupem dins de classes que actuen com a simples contenidors (recordeu `Geometria.areaRectangle(...)` de la UT3).

Aquest enfocament funciona bé per a programes menuts, però quan el programari creix les **dades** i les **funcions** que les manipulen acaben escampades per tot el codi i resulta difícil saber qui modifica què. Pensem, per exemple, en un joc del **Parxís**: hi ha caselles, fitxes, daus, jugadors... Cadascun d'aquests elements té les seues pròpies dades (color, posició, valor...) i el seu propi comportament (moure's, menjar, llançar...).

La **Programació Orientada a Objectes (POO)** proposa organitzar el programa precisament així: com un conjunt d'**objectes** independents que tenen les seues pròpies dades i el seu propi funcionament, i que col·laboren entre ells enviant-se missatges. Java és un llenguatge **orientat a objectes**: la POO és el seu paradigma principal.

En aquesta unitat farem el salt des de la classe com a "caixa de funcions" fins a la classe com a **plantilla per a crear objectes**.

!!! info "Objectius de la Unitat Temàtica 5 (RA2, RA4)"
    * **Paradigma orientat a objectes:** Comprendre la diferència entre la programació procedimental i la POO, i els conceptes d'**encapsulació** i **abstracció**.
    * **Objectes:** Identificar la identitat, l'estat i el comportament d'un objecte, i entendre que els objectes es manipulen mitjançant **referències**.
    * **Classes:** Definir classes amb atributs i mètodes, i representar-les amb la notació **UML**.
    * **Creació d'objectes:** Declarar referències, instanciar objectes amb l'operador `new` i conéixer el paper del **recol·lector de fem** (*garbage collector*).
    * **Modificadors d'accés:** Aplicar correctament `private`, *package-private*, `protected` i `public` per a garantir l'ocultació de la informació.
    * **Mètodes:** Definir mètodes d'instància, amb paràmetres i valor de retorn, i sobrecarregar-los.
    * **Constructors:** Implementar constructors per defecte, parametritzats, sobrecarregats i de còpia.
    * **La referència `this`:** Utilitzar `this` per a accedir als atributs de l'objecte actual i per a encadenar constructors.
    * **Membres `static`:** Distingir entre atributs i mètodes d'instància i atributs i mètodes de classe.
    * **Getters i setters:** Exposar de manera controlada els atributs privats d'una classe.
    * **Àmbit de les variables:** Diferenciar atributs, variables locals i variables de bloc, i entendre com es passen els objectes com a paràmetres.
