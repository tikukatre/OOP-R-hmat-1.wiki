### Objektorienteeritud programmeerimise rühmatöö

**Autorid:** Katre Tiku ja Liisa Tatar

**Kirjeldus:**  

Praguses olukorras on eriti oluline, et inimesed hoolitseksid endiselt enda eest isegi kui nädalaid peab kodus püsima. Tuleks kodus end liigutada ja ka natuke jälgida kaloreid, et hoida enda kehakaal endale sobivas järgus. Meie programm aitab leida näiteks päevast energiavajadust, kalorite hulka toidukoguse kohta. Programm soovitab ka suvalise tegevuse etteantud tegevuste listis ja väljastab tegevuse kalorikulu. 

**Kasutusjuhis:**  

Programmi jooksutades ilmub ekraanile aken, kus on kirjas juhend andmete sisestamiseks.
Andmed tuleb siestada vastavas järjekorras, ilma komadeta ja eraldades andmed üksteisest tühikutega:  
Sugu nimi vanus pikkus(m) kehakaal(kg) aktiivsus toit kogus kalorid(100g kohta).  
Aktiivsus valida numbrina 1-4: 1-Minimaalne kehalineaktiivsus; 2-Kerge (1-2 korda nädalas liikumist); 3-Keskmine(3-5 korda nädalas); 4-Väga aktiivne (iga päev). 


**Klassid:** 
 
Klass Isik: Klass isiku loomiseks, väärtustab konstruktoriga privaatsed isendiväljad nagu isiku nimi, vanus, pikkus, kehakaal ja aktiivsus. Klassis on olemas get ja set meetodid. Klassis on meetodid, mis ei olene isiku soost. Isendimeetodiks on kehamassiindeks ja abstraktne meetod BMR, põhilise ainevahetuse kiiruse leidmiseks.

Klass Mees: Klass Isiku alamklass, konstruktor väärtustab Isiku klassist saadud väärtused. Kasutab abstraktset meetodit mehe põhilise ainevahetuse kiiruse leidmiseks. Klassis arvutatakse ka inimesele vajaminevad kalorid, mis on tingitud isiku aktiivsusest ja ainevahetuse kiirusest.

Klass Naine: Klass Isiku alamklass, konstruktor väärtustab Isiku klassist saadud väärtused. Kasutab abstraktset meetodit naise põhilise ainevahetuse kiiruse leidmiseks. Klassis arvutatakse ka inimesele vajaminevad kalorid, mis on tingitud isiku aktiivsusest ja ainevahetuse kiirusest.

Klass Toit: Klass toidust, väärtustab konstruktoriga privaatsed isikuväljad nagu toit(ehk siis mida söödi), kogus(kui palju söödi) ning kalorite sisaldus 100g toidu kohta. Klassis on olemas get ja set meetodid. Klassis on meetod, mis arvutab välja kui palju saadi kaloreid sellest toidukogusest.

Peaklass: Kasutajalt sisendite küsimine JOptionsPane meetodite abil. Toidu loomine ja tema andmete kuvamine. Isikute loomine vastavalt soole ja isendimeetodite kasutamine. Meetod tegevusKulutabToidu, mis võrdleb tegevuse tegemisel kulutatud kalorid toidust saadud kaloritega.

  
**Projekti protsess:**
* Idee välja mõtlemine
* Erinevate tervislikku toitumise ja treeningute lehekülgede uurimine ja valemite otsimine. 
* Programmi kirjutamine
* Vigade parandamine
* Programmi kasutajasõbralikumaks muutmine  

**Rühmaliikmete panus:**
* Katre: Teema uurimine ja valemite leidmine (~3h)  
Isiku, mees ja naine klasside skelettide loomine. Isiku klassi abstraktsete meetodi BMR ja isendimeetodidte kehamassiindeks, tegevuseSuvalineSoovitus, soovitus, kaloritekulu loomine. Klassides Mees ja Naine BMR meetodi ülekatmine. Peaklassi meetodi tegevusKulutabToidu loomine ja andmete siestamiste seadistamine (~8h)
* Liisa: 
Teema uurimine, projekti nõudmistega tutvumine. Klasside täiendamine, klassi Toit loomine. Klassides Mees ja Naine toString ja vajaminevad kalorid ülekatmine, isendimeetodite loomine, peaklassi täiendamine, töö ülevaatamine. (~9h)

**Tegemise mured:**  
Mureks oli andmete sisestamine ning kuidas seda kõige effektiivsemalt teha. Algselt oli plaanis kasutada argumente käsurealt, kuid siis tekkis mure, et me ei saa kuvada käivitamise alguses kasutajale sisestamisjuhendit, sest andmed peavad juba käivitamisel sisestatud olema. Leidsime, et rühmatöö juhendis pakutud JOptionPane  meetodid lahendasid selle mure. Nüüd olid mureks ainult, see et me polnud  tuttavad JOptionPane klassiga. Mure oli ka, et kas kõik valemid on õiged ja ega me midagi sassi ei ajanud kuskil.
  
**Hinnang oma tööle:**   
 
Töö lõpptulemusega oleme üsna rahul, arvestades kui hilja alustasime oma projektiga. Arendamist vajaks andmete sisestamine, et saaks isiku infot ja toidu infot eraldi sisestada ning ka sisestada nimetusi mitme sõnaliselt soovi korral. Võiks lisada ka valiku tegevuste juurde lisamiseks tegevuste valikulisti.  

**Programmi testimine:**  
Testimine erinevate andmetega ning saadud tulemuste kontrollimine käsitsi või internetis olevate kalkulaatoritega. Samuti Math.random-i eraldi testimine, et näha kas ta võtab õiges ulatuses andmeid.



