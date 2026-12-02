# Flexbox – Dungeon Game felület

A feladatban egy egyszerű dungeon-játék felületének elrendezését alakítjuk ki. A HTML-ben három fő rész található: a vezérlőgombok, a játéktér és az információs sáv. A CSS Flexbox segítségével rendezi ezeket egymáshoz képest, illetve a gombokat és az információkat egymáshoz képest.

A legfontosabb, hogy **mindig azt nézzük meg, melyik elem kapja a `display: flex` beállítást**. Ez az elem lesz a flexkonténer, és közvetlen gyermekei lesznek a flexelemek.

---

## 1. A HTML szerkezete – miből áll az oldal?

A feladat lényeges HTML-részlete:

```html
<div class="container">
    <div class="controls">
        <button>Load Game</button>
        <button>Save Game</button>
        <button disabled>Restart</button>
        <button>Quit</button>
    </div>

    <table class="dungeon">
        ...
    </table>

    <div class="info">
        <label>Score: <output>10</output></label>
        <label>Health: <output>5</output></label>
        <label>Level: <output>3</output></label>
    </div>
</div>
```

A `.container` közvetlen gyermekei tehát:

1. `.controls` – a vezérlőgombokat tartalmazó rész;
2. `table.dungeon` – maga a játéktér;
3. `.info` – a pontszámot, az életerőt és a pályaszintet mutató rész.

A gombok a `.controls` gyermekei, a három információs mező pedig az `.info` gyermekeleme.

Ez a hierarchia azért fontos, mert a Flexbox mindig a flexkonténer **közvetlen gyermekeinek** elrendezését szabályozza. Nem rendezi át automatikusan az összes belső leszármazottat.

---

## 2. A külső konténer flexkonténerré alakítása

Kezdjük a CSS első szabályával:

```css
div.container {
    background-color: indigo;
    display: flex;
    flex-direction: column;
    font-family: sans-serif;
    gap: 1rem;
    padding: 1rem;
    width: fit-content;
}
```

### 2.1. `display: flex` – a gyermekek flexelemekké válnak

A `display: flex` hatására a `.container` **flexkonténer** lesz. Közvetlen gyermekei – a `.controls`, a `table.dungeon` és a `.info` – flexelemekké válnak.

Alapértelmezésben a Flexbox főtengelye vízszintes (`row`), ezért a három gyermek egymás mellé kerülne. A következő tulajdonság azonban ezt megváltoztatja.

### 2.2. `flex-direction: column` – a gyermekek egymás alá kerülnek

A `flex-direction` a főtengely irányát határozza meg.

```css
flex-direction: column;
```

A `column` érték azt jelenti, hogy a főtengely függőleges. Ezért a `.container` közvetlen gyermekei **egymás alatt** helyezkednek el:

```text
.container (flexkonténer)
│
├── .controls
│
├── table.dungeon
│
└── .info
```

Vagyis először a vezérlőgombok sora, alatta a játéktér, végül az információs sáv jelenik meg.

Fontos: ettől a gombok még nem kerülnek egymás alá vagy mellé külön szabályozás nélkül. A `.container` csak a saját közvetlen gyermekeinek elrendezését szabályozza. A gombok elrendezését majd a `.controls` saját Flexbox-beállítása határozza meg.

### 2.3. `gap: 1rem` – távolság a közvetlen gyermekek között

A `gap` a flexkonténer közvetlen flexelemei közötti térközt állítja be.

Ebben az esetben a `.controls`, a játéktábla és az `.info` közé kerül térköz. Nem a gombok közötti távolságot szabályozza, mert azok nem a `.container`, hanem a `.controls` közvetlen gyermekei.

### 2.4. `padding: 1rem` – belső térköz

A `padding` a konténer belső széle és a tartalma közötti távolságot adja meg.

Itt az indigo háttérszínű külső területen belül hagy helyet a tartalom körül. Ez nem a gyermekek egymás közötti távolsága – arra a `gap` szolgál.

### 2.5. `width: fit-content` – a tartalomhoz igazodó szélesség

A `fit-content` hatására a konténer szélessége a tartalmához igazodik, a rendelkezésre álló hely és a tartalom méretének figyelembevételével. Nem tölti ki automatikusan a teljes rendelkezésre álló vízszintes területet.

A többi deklaráció szerepe:
- `background-color: indigo` – a külső konténer háttérszíne;
- `font-family: sans-serif` – a konténerben lévő szövegek betűtípusa.

---

## 3. A vezérlőgombok saját flexkonténere

A következő CSS-szabály:

```css
div.controls {
    display: flex;
    flex-direction: row;
    gap: 1rem;
}
```

A `.controls` a külső `.container` egyik flexeleme. Ugyanakkor **saját maga is flexkonténerré válik**, mert neki is van `display: flex` beállítása.

A közvetlen gyermekei a négy gomb, ezért ez a szabály a gombok elrendezését befolyásolja.

### 3.1. `display: flex`

A négy gomb flexelemmé válik. A Flexbox alapértelmezett főtengelye vízszintes, de ezt a következő sorban kifejezetten meg is adjuk.

### 3.2. `flex-direction: row`

A gombok egymás mellett, egy sorban helyezkednek el:

```text
.controls (flexkonténer)
│
├── Load Game
├── Save Game
├── Restart
└── Quit
```

Ez a beállítás a `.container` `flex-direction: column` értékétől független. A külső konténer a saját közvetlen gyermekeit rendezi függőlegesen, a `.controls` pedig a saját gombjait vízszintesen.

### 3.3. `gap: 1rem`

A négy gomb között egyforma térközt hoz létre.

**A `gap` mindig azon a flexkonténeren hat, amelyen beállítjuk.** A `.container` `gap` értéke a három fő részt választja el, a `.controls` `gap` értéke pedig a gombokat.

---

## 4. A gombok méretezése

```css
div.controls button {
    flex: 1;
    font-size: large;
    padding: 1rem;
}
```

Ez a szelektor a `.controls` elemen belüli gombokat választja ki.

### 4.1. `flex: 1`

A `flex` rövidített tulajdonság, amely a flexelem növekedését, zsugorodását és kezdeti főtengely menti méretét szabályozza.

A `flex: 1` ebben a példában azt eredményezi, hogy a gombok egyenlő arányban részesülnek a rendelkezésre álló helyből. Mivel mindegyik gomb ugyanazt az értéket kapja, azonos szélességűek lesznek a soron belül.

Ezért nem a gombok szövegének hossza határozza meg önmagában a végső szélességüket: a Flexbox elosztja közöttük a rendelkezésre álló helyet.

### 4.2. A többi tulajdonság

- `font-size: large` – nagyobb betűméretet ad a gombok szövegének.
- `padding: 1rem` – belső térközt ad a gombok tartalma körül, így magasabbak és kényelmesebben kattinthatók lesznek.

---

## 5. Az információs sáv saját flexkonténere

```css
div.info {
    background-color: indigo;
    color: white;
    display: flex;
    flex-direction: row;
    font-size: x-large;
    justify-content: space-around;
}
```

Az `.info` szintén a külső `.container` közvetlen gyermeke, tehát a külső konténerben flexelem. Ugyanakkor a saját három `label` gyermekét is Flexbox segítségével rendezi el.

### 5.1. `display: flex` és `flex-direction: row`

Az `.info` flexkonténerré válik, a három `label` pedig flexelem lesz. A `row` miatt az információk egymás mellett jelennek meg:

```text
Score: 10       Health: 5       Level: 3
```

### 5.2. `justify-content: space-around`

A `justify-content` a flexkonténer főtengelye mentén szabályozza az elemek elhelyezését.

Itt a főtengely vízszintes, ezért a `space-around` vízszintesen osztja el a rendelkezésre álló szabad helyet a három információs mező körül.

A szélső elemek előtt és után is van térköz, a belső hézagok pedig ennek megfelelően nagyobbak.

### 5.3. A többi tulajdonság

- `background-color: indigo` – az információs sáv háttere.
- `color: white` – az öröklődő szövegszín fehér lesz.
- `font-size: x-large` – nagyobb betűméretet állít be az információkhoz.

---

## 6. Az információs mezők megjelenítése

```css
div.info label {
    text-align: center;
}

div.info output {
    color: gold;
    font-weight: bold;
}
```

Ezek a szabályok már nem a Flexbox elrendezését módosítják.

- A `text-align: center` a `label` elemeken belüli szöveget középre igazítja.
- A `color: gold` az `output` elemekben megjelenő értékeket aranyszínűvé teszi.
- A `font-weight: bold` félkövérre állítja ezeket az értékeket.

Az `output` például a pontszámot tartalmazó `10` értéket jeleníti meg. A Flexbox szempontjából a három `label` a közvetlen flexelem; az `output` ezek belső tartalmának része.

---

## 7. A játéktábla – itt nem Flexbox rendezi a mezőket

A játéktér egy HTML-táblázat:

```html
<table class="dungeon">
    <tbody>
        <tr>
            <td class="wall"></td>
            <td></td>
            ...
        </tr>
    </tbody>
</table>
```

A táblázat sorokból (`tr`) és cellákból (`td`) épül fel. A cellák elrendezését a böngésző táblázat-elrendezési szabályai határozzák meg, nem a Flexbox.

A hozzá tartozó CSS:

```css
table.dungeon {
    border-collapse: collapse;
}

table.dungeon td {
    background-color: lightgray;
    font-size: 200%;
    height: 4rem;
    text-align: center;
    vertical-align: middle;
    width: 4rem;
}
```

- `border-collapse: collapse` – a táblázat szomszédos celláinak szegélyeit összevonja.
- `background-color: lightgray` – a cellák alapértelmezett háttérszíne.
- `font-size: 200%` – a cellák tartalmának betűméretét a szülő betűméretének kétszeresére állítja.
- `height: 4rem` és `width: 4rem` – megadja a cellák magasságát és szélességét.
- `text-align: center` – vízszintesen középre igazítja a cellák szöveges tartalmát.
- `vertical-align: middle` – függőlegesen középre igazítja a cellák tartalmát.

### 7.1. A különböző mezőtípusok

A HTML-ben a cellák különböző CSS-osztályokat kapnak:

- `.wall` – fal;
- `.water` – víz;
- `.bat` – denevér;
- `.scorpion` – skorpió;
- `.gem` – drágakő;
- `.hero` – a játékos karaktere.

Például:

```css
table.dungeon td.wall {
    background-color: dimgray;
}

table.dungeon td.water {
    background-color: royalblue;
}
```

Ezek az osztályok a megfelelő cellák háttérszínét módosítják.

Az állatok és a karakter megjelenítése pszeudoelemekkel történik:

```css
table.dungeon td.bat::before {
    content: "\1F987";
}
```

A `::before` pszeudoelem a kiválasztott cella tartalma elé illeszti a `content` értékét. A `\1F987` egy Unicode-kód, amely a denevér emojit jeleníti meg.

Ugyanez az elv érvényes a skorpióra, a drágakőre és a karakterre is.

A `:hover` pszeudoosztály:

```css
table.dungeon td:hover {
    background-color: cornsilk;
}
```

akkor érvényesül, amikor az egérmutató egy cella fölé kerül. Ilyenkor a cella háttérszíne megváltozik.

---

## 8. Reszponzív elrendezés – `@media (orientation: portrait)`

A CSS végén:

```css
@media (orientation: portrait) {
    div.container {
        flex-direction: row;
    }

    div.controls {
        flex-direction: column;
    }

    div.info {
        flex-direction: column;
    }
}
```

Ez egy **médialekérdezés (media query)**. A benne szereplő szabályok csak akkor lépnek életbe, ha a megjelenítési terület álló tájolású (`portrait`).

Az `orientation: portrait` nem azt vizsgálja, hogy milyen eszközön fut az oldal, hanem azt, hogy a böngésző megjelenítési területe magasabb-e a szélességénél.

### 8.1. A külső konténer irányának megfordítása

Alapértelmezett, fekvő tájolásnál:

```css
div.container {
    flex-direction: column;
}
```


Álló tájolásnál a médialekérdezés felülírja ezt:

```css
div.container {
    flex-direction: row;
}
```

Ekkor a három közvetlen gyermek egymás mellé kerül.

### 8.2. A gombok elrendezésének megfordítása

Álló tájolásnál:

```css
div.controls {
    flex-direction: column;
}
```

A gombok egymás alá kerülnek, mert a `.controls` főtengelye függőleges lesz.

### 8.3. Az információs mezők elrendezésének megfordítása

Álló tájolásnál:

```css
div.info {
    flex-direction: column;
}
```

A három információs mező szintén egymás alá kerül.

**Fontos:** a médialekérdezésben szereplő `flex-direction` értékek nem egyetlen közös konténerre vonatkoznak. Mindhárom szabály más-más flexkonténer saját gyermekelemeinek elrendezését módosítja.
