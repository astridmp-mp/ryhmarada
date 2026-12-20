# GitHubi kasutamise juhend

Digiloovtöö tegemisel kasutate GitHubi oma rühma töö korraldamiseks, töötulemuste salvestamiseks ja töö edenemise jälgimiseks.

Sellest juhendist leiate digiloovtöö tegemiseks vajalikud GitHubi kasutamise juhised. Te ei pea kõiki GitHubi võimalusi kohe tundma õppima. Kasutage juhendit vastavalt vajadusele kogu projekti jooksul.

## Teie rühma töökeskkond GitHubis

Digiloovtöö tegemisel kasutate GitHubis kolme omavahel seotud osa:

- **Repositoorium (Repository)** – mida teha? Siit leiate digiloovtöö juhendid, mallid ja abimaterjalid.
- **Wiki** – mida lõime? Siia koondate oma rühma töötulemused, näiteks projekti kirjelduse, persoona, küsitluse tulemused, prototüübi lingid ja vahekokkuvõtted.
- **Kanban-tahvel (Projects)** – kuidas töö edeneb? Siin planeerite ülesandeid, jagate vastutust, määrate tähtaegu ja jälgite ülesannete edenemist.

## Kuidas alustada?

Õpetaja annab teile ligipääsu teie rühma GitHubi töökeskkonnale. Enne töö alustamist veenduge, et kõik rühmaliikmed pääsevad ligi repositooriumile, Wikile ja Kanban-tahvlile ning saavad seal vajalikke muudatusi teha.

Repositooriumi avalehel (`README`) leiate lingid digiloovtöö juhenditele ja teistele vajalikele materjalidele.

Kui teil tekib ligipääsuga probleeme, pöörduge õpetaja poole.

## Ülesannete loomine

Esimese sprindi [kolm ülesannet](juhendid/planeeritavad-issued.md) on juba tahvlil. Uue kaardi loomisel järgige alltoodud juhiseid.

GitHubis nimetatakse tööülesannet *issue*'ks. Iga ülesanne peaks olema piisavalt konkreetne, et oleks arusaadav, mida on vaja teha ja millal saab ülesande lugeda lõpetatuks.

Uue ülesande loomiseks avage oma rühma repositooriumis vahekaart **Issues** ja vajutage nuppu **New issue**. Kasutage digiloovtöö jaoks ettevalmistatud ülesande malli.

Ülesande loomisel pange kirja:
- ülesande pealkiri;
- ülesande kirjeldus;
- oodatav tulemus ehk mille järgi saate aru, et ülesanne on valmis;
- ülesande tähtaeg.

Määrake ülesandele vastutaja (**Assignee**) ning lisage ülesanne oma rühma Kanban-tahvlile (**Projects**).

Kui ülesanne on liiga mahukas, jagage see väiksemateks ülesanneteks. Ülesande eest vastutamine ei tähenda, et vastutaja peab kogu töö üksinda ära tegema.

Valige projekt **RühmaRada** ja lisage silt **opilasprojekt**, et uus ülesanne ilmuks [õpilaste tahvlile](https://github.com/users/astridmp-mp/projects/1/views/6). Lisage ka vastava sprindi silt (**Label**): `Sprint 1`, `Sprint 2`, `Sprint 3` või `Sprint 4`. Siltide abil saate Kanban-tahvlil kuvada ainult käimasoleva sprindi ülesandeid.

## Kanban-tahvli kasutamine

Kanban-tahvel aitab teil saada ülevaate rühma ülesannetest ja nende edenemisest. Iga ülesanne on tahvlil eraldi ülesandekaardina, mida saate vastavalt töö edenemisele ühest tulbast teise liigutada.

Teie rühma Kanban-tahvlil on viis tulpa:

| Tulp | Tähendus |
| :--- | :--- |
| **Backlog – ootel** | Ülesanded, mida on vaja tulevikus teha, kuid mida ei ole veel plaanis alustada. |
| **Ready – alustamiseks valmis** | Ülesanded, mille tegemist saab alustada. |
| **In progress – tegemisel** | Ülesanded, millega parajasti tegeletakse. |
| **In review – ülevaatamisel** | Ülesanded, mille tulemus on valmis, kuid vajab veel kaaslase ülevaatamist. |
| **Done – tehtud** | Ülesanded, mille oodatav tulemus on saavutatud ja üle vaadatud. |

Ülesande alustamisel liigutage selle ülesandekaart tulpa **In progress**. Kui olete ülesande lõpetanud, liigutage ülesandekaart tulpa **In review** ja paluge rühmakaaslasel tulemus üle vaadata. Kui tulemus vastab kokkulepitule, liigutage ülesandekaart tulpa **Done**. Kui ülesanne vajab veel täiendamist, liigutage see tagasi tulpa **In progress**.

Hoidke Kanban-tahvel ajakohasena kogu sprindi jooksul, mitte ainult sprindi alguses ja lõpus.

## Töötulemuste linkimine

Kui ülesande käigus valmis dokument, tabel, prototüüp või muu materjal, lisage Kanban-tahvlil vastava ülesandekaardi juurde link töötulemusele. Nii leiavad rühmakaaslased ja õpetaja ülesandega seotud töötulemuse hõlpsasti üles.

Näiteks:
- küsitluse koostamise ülesandekaardi juurde lisage link küsitlusele;
- andmete analüüsimise ülesandekaardi juurde lisage link arvutustabelile;
- persoona koostamise ülesandekaardi juurde lisage link vastavale Wiki lehele.

Ülesandekaardi juurde ei ole vaja töötulemuse sisu ümber kopeerida. Piisab lingist. Veenduge, et rühmakaaslastel ja õpetajal on lingitud materjalile ligipääs.

## Wiki kasutamine

[Wiki](https://github.com/astridmp-mp/ryhmarada/wiki) on teie rühma ühine koht digiloovtöö tulemuste dokumenteerimiseks. Täiendage Wikit jooksvalt kogu projekti jooksul.

Olemasoleva Wiki lehe muutmiseks:
1. Avage oma rühma repositooriumis vahekaart **Wiki**.
2. Avage leht, mida soovite muuta.
3. Vajutage nuppu **Edit**.
4. Tehke vajalikud muudatused.
5. Salvestage muudatused nupuga **Save Page**.

Uue lehe loomiseks vajutage Wikis nuppu **New Page**, lisage lehe pealkiri ja sisu ning salvestage leht.

Wiki lehtede vormindamiseks kasutage Markdowni. See võimaldab lisada tekstile pealkirju, loetelusid, tabeleid, pilte ja linke. Vormindusvõtete kohta leiate näiteid [GitHubi ametlikust Markdowni juhendist (inglise keeles)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

Enne lehe salvestamist saate vahekaardil **Preview** vaadata, kuidas vormindatud sisu välja näeb.

Kui töötulemus asub mõnes teises digikeskkonnas, lisage Wiki lehele selle link. Veenduge, et lingitud materjal on rühmakaaslastele ja õpetajale kättesaadav.

### Wiki lehtede muudatuste ajalugu

GitHub säilitab Wiki lehtedel tehtud muudatuste ajaloo. Selle abil saate vaadata, kes ja millal lehte muutis, milliseid muudatusi tehti ning milline oli lehe varasem sisu.

Muudatuste ajaloo vaatamiseks avage vastav Wiki leht ja vajutage lehe versioonide arvule (**Revisions**).

Muudatuste ajalugu võib olla abiks näiteks siis, kui soovite võrrelda töö varasemaid versioone või leida kogemata kustutatud teksti.

## Turvalisus ja andmekaitse

GitHubis töötades pidage meeles järgmisi põhimõtteid:
- Kasutage igaüks oma kasutajakontot ja ärge jagage oma parooli teistega.
- Ärge avaldage projektis enda ega teiste inimeste isikuandmeid.
- Ärge lisage GitHubi paroole ega muud konfidentsiaalset teavet.
- Enne materjali lisamist või linkimist veenduge, et seda on lubatud jagada.
- Individuaalsed enesehindamised ja partnerhindamised esitage õpetaja määratud keskkonnas, mitte rühma ühises Wikis ega Kanban-tahvlil.

Pidage meeles, et GitHub säilitab muudatuste ajaloo. Kogemata avaldatud tundliku teabe kustutamine lehelt ei pruugi seda muudatuste ajaloost eemaldada. Kui olete kogemata sellist teavet avaldanud, pöörduge kohe õpetaja poole.
