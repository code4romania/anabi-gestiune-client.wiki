Proprietăți bun
- ID (camp obligatoriu, generat de baza de date)
- Nume - camp obligatoriu -  Coloana 'Obiect confiscare' in tabelul de confiscari)
- Descriere (Coloana 'descriere obiect confiscat' in tabelul de confiscari)
- Identificator - Optional (Ex: pt masini, nr de inmatriculare, sau seria de sasiu)
- Categorie (camp obligatoriu) - (Coloana 'Categorie obiect confiscat in tabelul de confiscari)
- Subcategorie 
- Stari anterioare bun (+proprietati specifice pt fiecare stare)
- Stare actuala bun + proprietati specifice stare
- Cantitate 
- Numar obiecte - cantitate bun 
- UM - unitate de masura pt cantitate bun
- Spațiu de depozitare - (obiect) unde este depozitat bunul

- Adresă bun (obiect) - (doar daca nu e depozitat intr-un spatiu de depozitare ) - unde este bunul 
- Valoare estimata (obiect)
- moneda valoare estimata
- estimata in moneda de mai sus

- Inculpat(i) - lista obiect Inculpat

- Proprietar(i) - lista obiect Proprietar

- Observații - camp liber
(exemple: prejudiciu achitat integral, tara privind ordin de indisponibilizare international, in vederea distrugerii)



Proprietăți stare bun
- stare
- proprietati specifice

Stare
- nume (camp obligatoriu) - una din: 
Sechestru
Confiscare
Ridicare Sechestru
Valorificare Anticipata
Valorificare Standard
Administrare simpla
Reutilizare sociala


- stari urmatoare posibile
Pentru Sechestru: Ridicare Sechestru, Confiscare, Valorificare Anticipata, Administrare simpla
Pentru Confiscare: Reutilizare sociala, Valorificare
Pentru Ridicare sechestru: - 
Pentru Valorificare anticipata: -
Pentru Valorificare standard: -
Pentru Administrare simpla: Ridicare sechestru, Valorificare anticipata, Valorificare standard
Pentru Reutilizare sociala: Valorificare


- constrangere: categorie bun permisa 
[ toate, mobile, imobile ]


- constrangere: suma evaluata minima pentru un bun 
[ ex: 150000 EUR ]



Proprietăți soluție
- Sursa: format in extenso/raportarea instantei intr-un centralizator/ambele
- Transmise pe mail/ Da/NU
- Nr. dosar - camp obligatoriu - string - ex:  25162/233/2016 (contine deci si ID-ul instantei, daca e trecut numarul de dosar national)

- Nr. dosar la parchet - ex 826/144/P/2015
- Instanță mapată - ID-ul instantei
     Ex: Judecatoria Galati
- Tip - Tipul soluției  -  Valori posibile: [ incheiere, sentinta, decizie, ordonanta ]

- Nr/ document -

- Data emiterii - (camp obligatoriu) data emiterii documentului
- Data primirii - (camp obligatoriu) Data la care a ajuns la Anabi documentul

- Definitiva / Nedefinitiva
- Data rămânerii definitive -


- Tip infracțiune - categoria mai generala a infractiunilor (ex: furt calificat)

            Valori posibile [ Furt calificat, Spalare bani, Coruptie, Altele ]

- Temei legal - text liber; scopul lui e sa avem o categorie si o subcategorie de pentru infractiuni; temeiul legal e cel mai specific
       - ex:  art. 228 alin. 1 - art. 229 alin 1 d Cp



Proprietăți inculpat
Un inculpat poate fi si persoana juridica.



- Tip inculpat

     Valori posibile: [ Inculpat, Altul ]
- Detalii Altul - in cazul in care tipul de inculpat e "Altul", aici se va specifica exact
- Persoana fizica sau juridica - boolean

- pf - obiect de tip persoana fizica

- pj - obiect de tip persoana juridica





Persoană fizică - proprietăți
- Nume (camp obligatoriu)
- Prenume (camp obligatoriu)
- Nationalitate (camp obligatoriu)
- identificator - camp liber
- CNP (camp obligatoriu) - pentru cei cu nationalitate RO (daca la Nationalitate au completat alta tara in afara de Romania, campul asta devine free form ca sa completeze anything they might need)
- Data de nastere -



Persoană juridică - proprietăți
- Nume (camp obligatoriu)
- Tara de care apartine (camp obligatoriu)
- CUI - pentru cei care apartin de RO 
- Identificator - camp liber - pentru cei care nu apartin de RO

     Unul din campurile CUI sau Identificator e camp obligatoriu.



Proprietar - proprietăți
- Tip: Persoana fizica / Persoana juridica 
- Persoana fizica (obiect)
- Persoana juridica (obiect)



Spațiu de depozitare - proprietăți
- ID - camp obligatoriu -  unic
- Nume - camp obligatoriu - unic

- Tip  - camp obligatoriu

contractat
necontractat
Terti
inculpat
institutie
agent privat
- Adresa - obiect

(Celelalte campuri cum ar fi tipul cladirii, suprafata, cine administreaza spatiul de depozitoare le vom adauga mai tarziu).

Adresa - proprietati
- Județ - camp obligatoriu, obiect

- Localitate - camp obligatoriu, camp liber

- Strada - camp liber

- Numar - numarul cladirii pe strada (string)

- Detalii - camp liber



Județ - proprietăți
prescurtare
nume complet
Proprietăți specifice stării Confiscat
- autoritatea catre care se fac despagubirile - dropdown/selectie de autoritati

(TODO  : lista de mai jos nu e verificata cu nimeni

Ministerul Educaţiei Naţionale şi Cercetării Ştiinţifice

Ministerul Sănătăţii

Ministerul Afacerilor Interne

Ministerul Public

Ministerul Justiţiei)





Proprietăți specifice Stare Sechestru
- Scop masura asiguratorie
       Valori posibile: [ Conf. specială, Amenda penala, Despagubiri acordate statului ]

Proprietăți specifice Stare valorificare anticipata sau Valorificare standard
- Numar inregistrare cerere de valorificare - camp obligatoriu
- Data inregistrare cerere de valorificare - camp obligatoriu
- Organ judiciar emitent - camp obligatoriu (Parchetul X, Tribunalul X)
- Tip document - camp obligatoriu
(valori posibile:  Adresa, Ordonanta, etc)

- Data comunicarii catre ANAF - (optional, pt bunurile valorificate prin ANAF)

- Stadiul procedurii de valorificare - camp liber 
Ex: Stadiul valorificarii: 
25.09.2017: Deplasare comisie eval la depozit pt inspectare bunuri; 
27.09.2017- informare instanta
- Ultima activitate - pare a fi legat de stadiu procedurii de valorificare, data ultimei actualizari
- Responsabil lucrare - camp obligatoriu - camp liber  - omul de la ANABI care se ocupa de valorificare, probabil nume si prenume
- Comisie de evaluare - obiect, optional (poate sa lipseasca)

- Valoare evaluata - camp obligatoriu - moneda + suma 
- Comisie de valorificare - obiect, optional (poate sa lipseasca)

- Suma de bani obtinuta in urma valorificarii - camp obligatoriu - moneda + suma



Comisie de evaluare - proprietăți
- Data deciziei de desemnare a comisiei - camp obligatoriu 
- Președinte comisie de evaluare - camp liber 
- Comisia de evaluare - camp liber (membrii ei)

Comisie de valorificare - proprietăți
- Data deciziei de desemnare a comisiei - camp obligatoriu
- Președinte comisie de valorificare - camp liber
- Comisia de valorificare - camp liber (membrii ei)

Instanță - proprietăți
- ID - camp obligatoriu

- Date de contact instanță - judecator delegat/grefier/numar de tel, etc/ - camp liber