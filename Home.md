### Objektorienteeritud programmeerimise rühmatöö

**Autorid:** Katre Tiku ja Liisa Tatar

**Kirjeldus:**  

Praguses olukorras on eriti oluline, et inimesed hoolitseksid endiselt enda eest isegi kui nädalaid peab kodus püsima. Tuleks kodus end liigutada ja ka natuke jälgida kaloreid, et hoida enda kehakaal endale sobivas järgus. Meie programm aitab leida näiteks päevast energiavajadust, kalorite hulga toidukoguse kohta. Programm soovitab ka suvalise tegevuse etteantud tegevuste listis ja väljastab tegevuse kalorikulu. 

**Kasutusjuhis:**  

Programmi jooksutades ilmub ekraanile aken, kus on kirjas juhend andmete sisestamiseks.

**Klassid:** 
 
Klass Isik: Klass isiku loomiseks, väärtustab konstruktoriga privaatsed isendiväljad nagu isiku nimi, vanus, pikkus, kehakaal ja aktiivsus. Klassis on olemas get ja set meetodid. Klassis on meetodid, mis ei olene isiku soost. Isendimeetodiks on kehamassiindeks ja abstraktne meetod BMR, põhilise ainevahetuse kiiruse leidmiseks.

Klass Mees: Klass Isiku alamklass, konstruktor väärtustab Isiku klassist saadud väärtused. Kasutab abstraktset meetodit mehe põhilise ainevahetuse kiiruse leidmiseks. Klassis arvutatakse ka inimesele vajaminevad kalorid, mis on tingitud isiku aktiivsusest ja ainevahetuse kiirusest.

Klass Naine: Klass Isiku alamklass, konstruktor väärtustab Isiku klassist saadud väärtused. Kasutab abstraktset meetodit naise põhilise ainevahetuse kiiruse leidmiseks. Klassis arvutatakse ka inimesele vajaminevad kalorid, mis on tingitud isiku aktiivsusest ja ainevahetuse kiirusest.

Klass Toit: Klass toidust, väärtustab konstruktoriga privaatsed isikuväljad nagu toit(ehk siis mida söödi), kogus(kui palju söödi) ning kalorite sisaldus 100g toidu kohta. Klassis on olemas get ja set meetodid. Klassis on meetod, mis arvutab välja kui palju saadi kaloreid sellest toidukogusest.

Peaklass: 
  
**Projekti protsess:**
* Idee välja mõtlemine
* Erinevate tervislikku toitumise ja treeningute lehekülgede uurimine ja valemite otsimine. 
* Programmi kirjutamine
* Vigade parandamine
* Programmi kasutajasõbralikumaks muutmine  

**Rühmaliikmete panus:**
* Katre: Teema uurimine ja valemite leidmine (~3h)  
Isiku, mees ja naine klasside skelettide loomine. Isiku klassi abstraktsete meetodi BMR ja isendimeetodidte kehamassiindeks, tegevuseSuvalineSoovitus, soovitus, kaloritekulu loomine. Klassides Mees ja Naine BMR meetodi ülekatmine. Peaklassi meetodi tegevusKulutabToidu loomine ja andmete sisestamiste seadistamine (~8h)
* Liisa: Teema uurimine, projekti nõudmistega tutvumine. Klasside täiendamine, klassi Toit loomine. Klassides Mees ja Naine toString ja vajaminevad kalorid ülekatmine, isendimeetodite loomine, peaklassi täiendamine, töö ülevaatamine. (~9h)

**Tegemise mured:**

**Programmi testimine:**  
  



