# **CSS Grid – a színes elrendezési feladat**

Ebben a példában a CSS Grid segítségével egy 4 oszlopból és 5 sorból álló rácsot hozunk létre. A színes elemek különböző méretű, névvel ellátott területeket foglalnak el.

## **1. Az oldal középre igazítása –&#x20;**`body`

```
body {
    align-items: center;
    display: flex;
    font-family: sans-serif;
    height: 100vh;
    justify-content: center;
    margin: 0;
}
```

A `body` Flexbox-konténer lesz. Közvetlen gyermeke a `div#grid`, ezért a teljes rácsot igazítja középre.

- `display: flex`: Flexbox-elrendezést hoz létre.
- `height: 100vh`: a body a böngészőablak magasságát teljesen kitölti. A `vh` a látható ablak magasságához viszonyít.
- `justify-content: center`: az alapértelmezett vízszintes főtengely mentén középre igazítja a rácsot.
- `align-items: center`: a kereszttengely mentén, vagyis függőlegesen is középre igazít.
- `margin: 0`: eltávolítja a böngésző alapértelmezett külső margóját.
- `font-family: sans-serif`: beállítja az alapértelmezett betűtípust.

## **2. A Grid-konténer**

```
#grid {
    aspect-ratio: 4 / 5;
    background-color: #ddd;
    border: 4px solid #555;
    box-sizing: border-box;
    display: grid;
    gap: 4px;
    grid-template-areas:
        "A A A B"
        "C C D E"
        "F . G E"
        "F H H E"
        "I J J K";
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(5, 1fr);
    height: 50vh;
    padding: 4px;
}
```

A HTML-ben a `div id="grid"` fogja közre az összes színes `div` elemet. A `display: grid` hatására ez az elem Grid-konténer lesz, közvetlen gyermekei pedig Grid-elemek.

- `display: grid`: bekapcsolja a CSS Grid elrendezést.
- `height: 50vh`: a rács magassága a böngészőablak magasságának fele.
- `aspect-ratio: 4 / 5`: 4:5 képarányt állít be, vagyis a szélesség és magasság aránya 4 az 5-höz.
- `gap: 4px`: 4 pixel távolságot hagy a rácselemek között.
- `padding: 4px`: belső térközt ad a rács tartalma és a keret közé.
- `border: 4px solid #555`: 4 pixel vastag, sötétszürke keretet rajzol.
- `background-color: #ddd`: világosszürke háttérszínt állít be.

### **Mit jelent a&#x20;**`box-sizing: border-box`**?**

Alapértelmezés szerint a megadott szélességhez és magassághoz a padding és a border hozzáadódhat. A `border-box` esetén ezek már beleszámítanak a megadott méretbe. Így a `height: 50vh` a kerettel és a belső térközzel együtt értendő.

## **3. Sorok és oszlopok létrehozása**

```
grid-template-columns: repeat(4, 1fr);
grid-template-rows: repeat(5, 1fr);
```

- `grid-template-columns`: az oszlopok számát és méretét határozza meg.
- `repeat(4, 1fr)`: négy egyenlő méretű oszlopot hoz létre.
- `grid-template-rows`: a sorok számát és méretét határozza meg.
- `repeat(5, 1fr)`: öt egyenlő méretű sort hoz létre.

Az `fr` a rendelkezésre álló hely arányos részét jelenti. A `1fr 1fr 1fr 1fr` négy egyenlő részre osztja a rendelkezésre álló szélességet. A `repeat(4, 1fr)` ennek rövidebb megadási módja.

## **4. A rácsterületek elnevezése –&#x20;**`grid-template-areas`

A példa egyik legfontosabb része:

```
grid-template-areas:
    "A A A B"
    "C C D E"
    "F . G E"
    "F H H E"
    "I J J K";
```

Minden idézőjelek közötti sor a rács egy sorát írja le. Az egyes betűk a cellákat jelölik. Az azonos, egymással szomszédos betűk egyetlen nagyobb területet alkotnak.

| Sor | 1. oszlop | 2. oszlop | 3. oszlop | 4. oszlop |
| --- | --------- | --------- | --------- | --------- |
| 1.  | A         | A         | A         | B         |
| 2.  | C         | C         | D         | E         |
| 3.  | F         | üres      | G         | E         |
| 4.  | F         | H         | H         | E         |
| 5.  | I         | J         | J         | K         |

Például:

- Az `A` terület az első sor első három oszlopát foglalja el.
- Az `E` terület a második, harmadik és negyedik sor utolsó oszlopában található.
- A `J` terület az ötödik sor második és harmadik oszlopát foglalja el.

A pont (`.`) üres cellát jelöl. Ebben a példában a harmadik sor második oszlopában nincs elnevezett terület.

Egy elnevezett területnek összefüggő téglalap alakúnak kell lennie. Ugyanazt a betűt nem használhatjuk két különálló terület megjelölésére.

## **5. HTML-elemek hozzárendelése –&#x20;**`grid-area`

A `grid-area` tulajdonság mondja meg, hogy az adott HTML-elem melyik elnevezett területre kerüljön.

```
#lavender {
    grid-area: A;
}

#yellow1 {
    grid-area: B;
}
```

A `lavender` azonosítójú elem az `A` területre, a `yellow1` azonosítójú elem pedig a `B` területre kerül.

A többi hozzárendelés:

```
#yellow2      { grid-area: D; }
#yellow3      { grid-area: G; }
#yellow4      { grid-area: K; }

#lightgreen1  { grid-area: C; }
#lightgreen2  { grid-area: H; }
#lightgreen3  { grid-area: J; }

#pink         { grid-area: E; }
#plum         { grid-area: F; }
#coral        { grid-area: I; }
```

Fontos: ebben a példában a HTML-elemek sorrendje nem határozza meg a végső elhelyezkedést. Minden elemhez külön `grid-area` értéket rendelünk, ezért az elem a megnevezett területre kerül.

## **6. Flexbox a Grid-elemek belsejében**

```
#grid > div {
    align-items: center;
    border-radius: 0.5em;
    display: flex;
    justify-content: center;
    border: 2px solid #555;
}
```

A `#grid > div` választó a `#grid` közvetlen `div` gyermekeit jelenti. Ezek az elemek a Grid elrendezésben kapják meg a helyüket, de saját maguk is Flexbox-konténerekké válnak.

- `display: flex`: Flexbox-elrendezést hoz létre az adott elem belsejében.
- `justify-content: center`: a belső tartalmat vízszintesen középre igazítja.
- `align-items: center`: a belső tartalmat függőlegesen középre igazítja.
- `border: 2px solid #555`: keretet ad az elemnek.
- `border-radius: 0.5em`: lekerekíti a sarkokat.

Tehát a Grid a nagyobb elemek rácson belüli helyét és méretét határozza meg, a Flexbox pedig az egyes elemek belső tartalmát igazítja.

## **7. Felirat létrehozása –&#x20;**`::before`**&#x20;és&#x20;**`attr()`

```
#grid > div::before {
    content: attr(class);
}
```

A `::before` pszeudoelem az adott HTML-elem tartalma elé illeszt megjelenített tartalmat. A `content` határozza meg, mi jelenjen meg.

Az `attr(class)` kiolvassa az elem `class` attribútumának értékét.

Például:

```
<div id="lavender" class="lavender"></div>
```

Ennél az elemnél az `attr(class)` értéke `lavender`, ezért ez a felirat jelenik meg a színes területen.

## **8. A színek beállítása**

```
.coral {
    background-color: coral;
}

.lavender {
    background-color: lavender;
}

.lightgreen {
    background-color: lightgreen;
}

.pink {
    background-color: pink;
}

.plum {
    background-color: plum;
}

.yellow {
    background-color: yellow;
}
```

Ezek az osztályválasztók a hozzájuk tartozó HTML-elemek háttérszínét állítják be. Például a `class="yellow"` attribútumú elemre a `.yellow` szabály vonatkozik.

## **9. A teljes működés összefoglalva**

1. A `body` Flexbox segítségével az oldal közepére igazítja a teljes rácsot.
2. A `#grid` elem a `display: grid` miatt Grid-konténer lesz.
3. A `grid-template-columns` négy oszlopot, a `grid-template-rows` öt sort hoz létre.
4. A `grid-template-areas` elnevezi és kialakítja a rácsterületeket.
5. A `grid-area` hozzárendeli a HTML-elemeket ezekhez a területekhez.
6. A színosztályok beállítják az elemek háttérszínét.
7. Az elemek saját Flexbox-beállításai középre igazítják a feliratokat.

**A lényegi különbség:** a Flexbox elsősorban egy dimenzióban – sorban vagy oszlopban – rendezi az elemeket. A CSS Grid kétdimenziós elrendezést biztosít: egyszerre kezelhetjük a sorokat, az oszlopokat és az ezekből kialakított területeket.