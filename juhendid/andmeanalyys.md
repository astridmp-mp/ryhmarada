# Andmete analüüsimise juhend

Küsitluse vastused aitavad teil mõista sihtrühma kogemusi ja vajadusi. Andmeid korrastades, arvutades ja diagramme koostades saate teha põhjendatud järeldusi ning otsustada, millist lahendust kavandada.

> Juhendis on rühmatöö näidisandmed. Kasutage oma projektis enda kogutud vastuseid, ka siis, kui teema on hoopis huviring või üritus. Sõnastage järeldused uuritud inimeste kohta.

## Andmete korrastamine

Laadige vastused tabelarvutusprogrammi ja säilitage algandmed muutmata. Korrastage andmed eraldi töölehel. Iga rida tähistab üht vastajat ja iga veerg üht küsimust.

### Näide andmetabelist

| Vastaja | K1. Mitu minutit kulus ülesannete jagamiseks? | K2. Mis segab sind rühmatöös kõige rohkem? | K3. Mitmes rühmatöös oled sel veerandil osalenud? | Märkused |
| :--- | :---: | :--- | :---: | :--- |
| V01 | 5 | Ebaselged ülesanded | 3 | |
| V02 | 10 | Ajapuudus | 4 | |
| V03 | | Ebaselged ülesanded | 2 | K1 – puuduv vastus |
| V04 | −5 | | −2 | K1 ja K3 – vigased vastused; K2 – puuduv vastus |

Tühi vastus ei ole null. Märkige puuduvad ja vigased vastused. Näiteks ei saa ülesannete jagamise aeg olla −5 minutit. Märkige selline vastus vigaseks ja jätke see vastava küsimuse arvutustest välja. Põhjendage väljajätmist. Ärge jätke vastuseid välja ainult seetõttu, et need ei toeta teie oletusi. Ärge muutke algseid vastuseid oletuste põhjal.

Lisage andmetabeli lõppu veerg „Märkused“, kuhu saate kirja panna puuduvad ja vigased vastused. Küsimuste nummerdamine aitab märkustes täpsustada, millise küsimuse vastusega on tegemist. Kui ühel vastajal on mitu puuduvat või vigast vastust, märkige need kõik. Ühe küsimuse vigane või puuduv vastus ei tähenda, et sama vastaja ülejäänud vastused tuleks analüüsist välja jätta. Kui kõik vastaja vastused on puuduvad või vigased, jätke need arvutustest välja, kuid säilitage vastaja rida andmetabelis koos vastavate märkustega.

## Statistilised näitajad

### Sobivate arvutusmeetodite valimine

Kõiki statistilisi näitajaid ei saa leida kõikide küsitluse vastuste puhul. Sobivate arvutusmeetodite valik sõltub sellest, millisel kujul on kogutud andmed.

- **Arvulised vastused** (näiteks minutite või kordade arv) – sagedus, suhteline sagedus, aritmeetiline keskmine, mediaan, mood, miinimum, maksimum ja ulatus.
- **Valikvastused** (näiteks „Ebaselged ülesanded“ või „Ajapuudus“) – sagedus, suhteline sagedus ja mood.
- **Skaalaküsimuste vastused** (näiteks „Mitte kunagi“ kuni „Alati“) – sagedus, suhteline sagedus, mediaan ja mood.
- **Vabas vormis tekstilised vastused** – rühmitage sarnased vastused teemade järgi ja otsige korduvaid mõtteid.

Vajaduse korral vaadake ka [küsitluse koostamise juhendi](kysitlus.md) küsimuseliikide tabelit.

### Sagedus ja suhteline sagedus

Sagedus näitab, mitu korda vastus esines. Suhteline sagedus näitab, kui suure osa vastustest see moodustab.

Näiteks kui 20 vastajast 8 valisid vastuseks „Ebaselged ülesanded“, on sagedus 8 ja suhteline sagedus 8 ÷ 20 = 0,4 ehk 40%.

Koostage sagedustabel. Suhtelise sageduse arvutamisel kasutage küsimusele kehtiva vastuse andnud inimeste arvu, mitte kõigi küsitluses osalenute arvu.

Kui vastajad said valida mitu vastusevarianti, arvutage iga variandi suhteline sagedus eraldi. Näiteks kui küsimusele vastas 20 inimest ja neist 12 valisid „Ebaselged ülesanded“ ning 15 valisid „Ajapuudus“, on nende vastusevariantide suhtelised sagedused vastavalt 60% ja 75%. Kuna iga inimene võis valida mitu vastusevarianti, võib protsentide summa olla suurem kui 100%.

| Funktsioon või arvutus | Mida teeb? | Näidisvalem |
| :--- | :--- | :--- |
| `COUNTIF` | Loendab, mitu korda esineb kindel vastus. | `=COUNTIF(C2:C21;"Ebaselged ülesanded")` |
| `COUNTA` | Loendab mittetühje lahtreid. | `=COUNTA(C2:C21)` |
| Suhteline sagedus | Jagab kindla vastuse sageduse kehtivate vastuste koguarvuga. | `=COUNTIF(C2:C21;"Ebaselged ülesanded")/COUNTA(C2:C21)` |

Vormindage suhtelise sageduse tulemus protsendina. Tabelis toodud suhtelise sageduse valem sobib ühe valikuga küsimuse puhul, kui lahtrivahemikus on ainult kehtivad vastused või tühjad lahtrid.

Mitmikvaliku korral loendage iga vastusevariandi valinud inimesed eraldi. Üks inimene läheb sama vastusevariandi puhul arvesse ainult üks kord.

### Aritmeetiline keskmine, mediaan, mood, miinimum, maksimum ja ulatus

Näiteks kulus viiel vastajal ülesannete jagamiseks 5, 5, 10, 15 ja 20 minutit. Oletame, et need arvud on tabeli lahtrites `B2:B6`.

| Näitaja | Mida näitab? | Näite tulemus | Valem |
| :--- | :--- | :---: | :--- |
| Aritmeetiline keskmine | Summa jagatud väärtuste arvuga | 11 min | `=AVERAGE(B2:B6)` |
| Mediaan | Järjestatud väärtuste keskmine liige (paarisarvu korral kahe keskmise keskmine) | 10 min | `=MEDIAN(B2:B6)` |
| Mood | Kõige sagedamini esinev väärtus | 5 min | `=MODE(B2:B6)` |
| Miinimum | Väikseim väärtus | 5 min | `=MIN(B2:B6)` |
| Maksimum | Suurim väärtus | 20 min | `=MAX(B2:B6)` |
| Ulatus | Maksimumi ja miinimumi vahe | 15 min | `=MAX(B2:B6)-MIN(B2:B6)` |

Kui ükski väärtus ei kordu, ei ole moodi. Andmetel võib olla ka mitu moodi, kui mitu väärtust esinevad võrdselt kõige sagedamini. Funktsioon `MODE` võib kuvada neist ainult ühe. Seetõttu kontrollige sagedustabelist, kas mõni teine väärtus esineb sama palju kordi. Näiteks andmete 2, 2, 3, 5, 5, 7 puhul on kaks moodi: 2 ja 5. Tekstiliste vastuste moodi leidke sagedustabelist.

Mõelge, mida iga näitaja teie küsimuse kontekstis tähendab.

### Soovitused valemite kasutamiseks

- Kasutage arvutamiseks tabelarvutusprogrammi valemeid.
- Asendage näidisvalemites olevad lahtrivahemikud oma andmete vahemikega.
- Arvestage, et programmi keele- ja piirkonnasätetest sõltuvalt võivad funktsioonide nimetused ja valemites kasutatavad eraldajad (`;` või `,`) erineda.
- Kontrollige arvutuste õigsust.

## Diagrammide koostamine

Koostage vähemalt kaks andmetele sobivat diagrammi. Mõelge, mida soovite diagrammiga näidata ning milline diagrammiliik (näiteks tulpdiagramm, sektordiagramm või joondiagramm) selleks kõige paremini sobib.

Kontrollige oma diagramme:
- [ ] Diagrammi liik sobib andmete ja eesmärgiga.
- [ ] Pealkiri ütleb, mida diagramm näitab.
- [ ] Vajaduse korral on lisatud telgede nimetused, ühikud ja legend.
- [ ] Diagramm vastab arvutustulemustele ning seda on lihtne lugeda.

## Järelduste tegemine

Kirjutage oma sõnadega vähemalt kaks arvutuste tulemustele toetuvat järeldust. Selgitage ka, mida kogutud andmete põhjal öelda ei saa ja miks.

### Näide

- **Arvutustulemus:** 12 vastajat 18-st ehk umbes 67% nimetas vastusena ebaselget ülesannete jaotust.
- **Põhjendatud järeldus:** Ebaselge ülesannete jaotus on küsitluses osalenute seas levinud probleem, sest seda nimetas umbes kaks kolmandikku vastajatest.
- **Põhjendamata oletus:** Õpilased ei taha koostööd teha. Küsitluse tulemus ei näita, kas õpilased tahavad koostööd teha või mitte.
- **Mida nende andmete põhjal öelda ei saa?** Me ei saa öelda, miks ülesannete jaotus on ebaselge. Samuti ei saa ühe kooli õpilaste vastuste põhjal teha järeldusi kõigi Eesti õpilaste kohta.

## Andmete põhjal otsustamine

Vaadake küsitluse tulemuste põhjal üle valitud probleem. Otsustage, kas jätkate sellega, täpsustate seda või muudate seda. Põhjendage otsust kogutud andmetega.

> **Näiteks:** Kuna 12 vastajat 18-st nimetas ebaselget ülesannete jaotust, keskendume lahendusele, mis aitab rühmaliikmetel näha, kes millise ülesande eest vastutab.
