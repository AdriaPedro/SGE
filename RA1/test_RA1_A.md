# Test RA1 (Versió A) — Identificació de sistemes ERP-CRM

## AVALUACIÓ TEST
 - Cada pregunta correcta suma 1 punt.
 - Cada resposta incorrecta resta 0,33 punts.

Aquest test consta de 33 preguntes tipus test (opció múltiple, resposta única) basades exclusivament en la teoria i les activitats treballades al RA1:

---

**1.** Quin dels següents NO és un repte típic esmentat a la implantació d'un ERP?

    A) Problemes tècnics
    B) Problemes relacionats amb les dades
    C) Problemes amb la mentalitat de l'empresa
    D) Problemes de facturació internacional

**Resposta:__D__**

**2.** Quina diferència fonamental hi ha entre justificar la inversió d'un ERP davant la direcció amb "reducció d'errors, millora en lliuraments i augment de conversió" (KPIs) versus amb "l'ERP és una tecnologia molt moderna"?

    A) No hi ha diferència, ambdues justificacions són igual de vàlides
    B) La primera es basa en resultats mesurables i vinculats als problemes reals diagnosticats a l'empresa, mentre la segona és una afirmació genèrica sense relació amb dades ni amb el diagnòstic concret del cas
    C) La segona és sempre més convincent per a la direcció
    D) Els KPIs no serveixen per justificar inversions

**Resposta:__B__**

**3.** Per què el KPI "reducció d'errors en facturació" és el més adequat per mesurar la millora en la gestió de factures després d'implantar l'ERP a TechNova, i no "nombre de campanyes actives"?

    A) Perquè les campanyes no es poden mesurar
    B) Perquè l'ERP no afecta la facturació
    C) Perquè el KPI ha de mesurar directament l'àrea de procés afectada (facturació), no un indicador d'un altre departament (màrqueting)
    D) Perquè el nombre de campanyes sempre disminueix amb un ERP

**Resposta:__B__**

**4.** En el model IaaS, quins elements gestiona el client?

    A) Només les aplicacions
    B) La virtualització, l'emmagatzematge, les xarxes i els servidors
    C) El sistema operatiu, el middleware, el runtime, les dades i les aplicacions
    D) Res, tot ho gestiona el proveïdor

**Resposta:__A__**

**5.** En el context de TechNova, quin seria l'error de raonament en algú que digués: "Com que Desenvolupament és el departament més gran (25 de 45 empleats), l'ERP s'hauria de triar només pensant en les seves necessitats (gestió de projectes) i no en la resta de departaments"?

    A) És un error, perquè el diagnòstic de TechNova mostra problemes en tots els departaments (RRHH, Vendes, Màrqueting, Administració) i un ERP ha d'integrar processos de tota l'empresa, no només del departament més gran
    B) És un raonament correcte, la mida del departament ho és tot
    C) Desenvolupament no necessita cap eina digital
    D) Els ERP només serveixen per a departaments de desenvolupament de software

**Resposta:__A__**

**6.** Quina és la justificació principal per recomanar un model SaaS per a TechNova en comptes d'IaaS o PaaS?

    A) TechNova necessita control total sobre el maquinari
    B) SaaS és sempre més barat que IaaS en qualsevol cas
    C) TechNova no necessita gestionar infraestructura ni plataforma pròpia, i vol reduir el cost de manteniment
    D) Els empleats de TechNova no saben programar

**Resposta:__C__**

**7.** Una empresa instal·la el seu ERP-CRM i, en comptes de documentar les incidències a mesura que sorgeixen, decideix esperar a fer-ho tot junt sis mesos després "quan hi hagi temps". Quina conseqüència negativa és més probable, segons els criteris de la teoria i les activitats?

    A) Cap, la documentació es pot fer sempre en qualsevol moment sense pèrdua d'informació
    B) El sistema deixarà de funcionar automàticament
    C) Es perdran detalls concrets (missatges d'error, passos de reproducció, causa) necessaris per construir una base de coneixement útil i evitar incidències recurrents
    D) Es reduirà el cost de llicència

**Resposta:__C__**

**8.** Un ERP vertical es caracteritza per:

    A) Estar especialitzat en un sector concret
    B) Ser genèric i adaptable a qualsevol sector
    C) No tenir mòduls
    D) Requerir sempre arquitectura de dues capes

**Resposta:__A__**

**9.** Quina llicència es caracteritza per un pagament únic que dona dret d'ús indefinit, amb cost addicional de manteniment anual?

    A) Llicència freemium
    B) Subscripció SaaS
    C) Llicència perpètua (on-premise)
    D) Llicència de codi obert

**Resposta:__C__**

**10.** Quin seria l'error de disseny si es proposa una arquitectura de dues capes (client-servidor directe) per a un ERP que ha de donar servei simultani, via navegador web, a centenars d'usuaris distribuïts en diverses seus?

    A) Cap, les dues capes són suficients per a qualsevol volum d'usuaris
    B) L'arquitectura de dues capes té escalabilitat i flexibilitat limitades i és més adequada per a petites empreses o entorns amb pocs usuaris, per la qual cosa no s'ajustaria bé a un escenari de centenars d'usuaris en diverses seus
    C) Les dues capes no permeten mai accés per navegador
    D) Les tres capes no es poden usar amb navegador web

**Resposta:__B__**

**11.** Quina relació hi ha entre el model de llicència freemium i el cas de HubSpot CRM?

    A) HubSpot és totalment de pagament des del primer usuari
    B) HubSpot és de codi obert
    C) HubSpot ofereix una versió gratuïta amb funcionalitats limitades i mòduls de pagament ampliats, típic del model freemium
    D) HubSpot no permet cap ús gratuït

**Resposta:__A__**

**12.** En l'exemple de la guia de correcció de l'activitat 1.5, per què es va canviar el mapatge de port de 5432:5432 a 5433:5432 al docker-compose.yml?

    A) Perquè Odoo no funciona amb el port 5432
    B) Perquè el port 5433 és obligatori per llei
    C) Perquè PostgreSQL dins de Docker no pot fer servir el port 5432 internament
    D) Perquè el port 5432 de l'amfitrió ja estava ocupat per una instal·lació local de PostgreSQL, i calia evitar el conflicte sense aturar el servei local

**Resposta:__D__**

**13.** SuiteCRM és un sistema CRM:

    A) Propietari i de pagament
    B) De codi obert i gratuït
    C) Exclusiu de Salesforce
    D) Integrat només dins Odoo

**Resposta:__C__**

**14.** Segons l'exemple metafòric de la teoria, el SaaS es compara amb:

    A) Llogar un terreny i construir-hi casa
    B) Llogar una casa a punt per decorar
    C) Allotjar-se en un hotel
    D) Comprar una casa

**Resposta:___C_**

**15.** Quin és l'argument principal per recomanar Odoo sobre Linux amb PostgreSQL en comptes de Windows Server amb SQL Server per a TechNova?

    A) L'equip de Desenvolupament ja coneix Linux i Odoo+PostgreSQL són programari lliure sense cost de llicència
    B) Windows Server no existeix en versió servidor
    C) PostgreSQL és més ràpid en tots els casos
    D) SQL Server no és compatible amb cap ERP

**Resposta:__A__**

**16.** Una empresa petita decideix implantar directament un ERP horitzontal molt genèric per a un sector extremadament regulat (per exemple, fabricació farmacèutica amb estrictes requisits de traçabilitat), argumentant que "és més barat i ràpid". Quin risc assenyala la teoria per a aquesta decisió?

    A) Cap, els ERP horitzontals sempre cobreixen totes les necessitats sectorials igual de bé que els verticals
    B) Els ERP horitzontals no permeten mai instal·lar-se en empreses de fabricació 
    C) Un ERP horitzontal, en no estar adaptat a processos sectorials molt específics, pot no cobrir amb la profunditat necessària requisits com la traçabilitat farmacèutica, a diferència d'un ERP vertical especialitzat
    D) La regulació del sector no té relació amb la tria de l'ERP

**Resposta:__C__**

**17.** Quina eina utilitza el departament de Desenvolupament de TechNova per gestionar els projectes?

    A) Jira
    B) Trello
    C) Asana
    D) Excel

**Resposta:__C__**

**18.** Una empresa que factura 60 milions d'euros anuals però només té 200 treballadors, segons els criteris de classificació per mida (superar els límits en dos de tres criteris), s'hauria de considerar:

    A) Sempre mitjana empresa, perquè el nombre de treballadors mana sobre la resta
    B) Possiblement gran empresa, si a més de superar el llindar de facturació (50M) també supera el de balanç (43M), ja que cal superar els límits en dos dels tres criteris
    C) Microempresa
    D) No es pot classificar mai una empresa amb aquestes dades

**Resposta:__B__**

**19.** Quina diferència hi ha entre verificar el sistema operatiu i verificar el SGBD durant la fase de verificació de la instal·lació?

    A) Verificar el SO implica comprovar serveis, connectivitat i recursos, mentre que verificar el SGBD implica comprovar que el servei de base de dades està actiu i que es pot connectar amb l'usuari creat
    B) Són exactament el mateix procés
    C) El SGBD no necessita verificar-se mai
    D) El SO no té serveis

**Resposta:__A__**

**20.** Si una empresa SaaS de CRM (com Salesforce) pateix una caiguda de servei, qui té la responsabilitat de gestionar la infraestructura i la plataforma afectades, segons el repartiment de control descrit a la teoria per al model SaaS?

    A) El client, perquè en SaaS té control total sobre la infraestructura
    B) Un tercer completament aliè al proveïdor i al client
    C) No hi ha cap responsable en el model SaaS
    D) El proveïdor del servei SaaS, ja que en aquest model el client no té cap control sobre l'aplicació, la plataforma ni la infraestructura

**Resposta:__D__**

**21.** Per què es recomana registrar la causa detectada i els passos per reproduir una incidència, i no només "no funcionava, ho vaig arreglar"?

    A) Perquè és més ràpid d'escriure
    B) Perquè una descripció genèrica no permet detectar problemes recurrents ni construir una base de coneixement útil per a l'equip tècnic
    C) Perquè els sistemes de tiquets no accepten text curt
    D) Perquè no és obligatori documentar incidències

**Resposta:__B__**

**22.** Segons el nombre de treballadors, una empresa amb 8 treballadors es considera:

    A) Petita empresa
    B) Microempresa
    C) Mitjana empresa
    D) Gran empresa

**Resposta:__B__**

**23.** Un tècnic instal·la Odoo utilitzant MySQL com a SGBD perquè "ja el coneix millor que PostgreSQL". Segons la teoria, quin problema principal té aquesta decisió?

    A) PostgreSQL és l'únic SGBD oficialment suportat per Odoo, per tant aquesta instal·lació pot provocar errors de funcionament i pèrdua de suport
    B) Cap, MySQL i PostgreSQL són intercanviables per a qualsevol ERP
    C) MySQL és més car que PostgreSQL
    D) Odoo no pot funcionar amb cap base de dades relacional

**Resposta:__A__**

**24.** Quin és un dels inconvenients típics del programari estàndard segons la teoria?

    A) Cost molt elevat de desenvolupament
    B) No sol adaptar-se perfectament a les especificitats de cap empresa
    C) Requereix anàlisi detallada de l'empresa
    D) És un procés llarg i propens a errors

**Resposta:__B__**

**25.** Per què la guia de correcció descarta implantar només un CRM per a TechNova?

    A) Perquè un CRM només cobriria la gestió comercial i de clients, no resoldria nòmines, comptabilitat ni coordinació de projectes
    B) Perquè els CRM sempre són més cars que els ERP
    C) Perquè TechNova no té clients
    D) Perquè els CRM no existeixen en format SaaS

**Resposta:__A__**

**26.** Compara el nivell de control que té l'usuari sobre la plataforma en els tres models de núvol: quin ordre, de MÉS a MENYS control sobre la plataforma, és correcte?

    A) IaaS > PaaS > SaaS
    B) SaaS > PaaS > IaaS
    C) PaaS > IaaS > SaaS
    D) Tots donen el mateix control sobre el SO

**Resposta:__C__**

**27.** Quin és un inconvenient dels ERP esmentat a la teoria?

    A) Redueix la productivitat sempre
    B) No permet prendre decisions en temps real
    C) Simplifica excessivament les comunicacions
    D) La implantació sol ser complexa i requereix la implicació de tota l'empresa

**Resposta:__D__**

**28.** L'escalat vertical consisteix en:

    A) Afegir més CPU, RAM o discos a un servidor existent
    B) Afegir més servidors treballant en paral·lel
    C) Crear rèpliques de bases de dades
    D) Contractar un servei SaaS

**Resposta:__A__**

**29.** Per a una empresa que ja té l'equip de Desenvolupament format en Linux (com TechNova) però que decideix finalment triar Microsoft Dynamics 365 com a ERP instal·lat en servidors propis (on-premise, no en format SaaS), quina implicació tècnica coherent amb la teoria s'hauria de valorar?

    A) Cap, Dynamics 365 funciona igual en qualsevol sistema operatiu
    B) Dynamics 365 només funciona amb PostgreSQL
    C) Dynamics 365 requereix Windows Server i SQL Server, per la qual cosa l'equip hauria d'assumir una corba d'aprenentatge o cost de suport extern per a un entorn diferent del que ja coneixen (Linux)
    D) Dynamics 365 no requereix cap sistema operatiu

**Resposta:__C__**

**30.** TechNova S.L. va ser fundada fa 8 anys a:

    A) Madrid
    B) València
    C) Girona
    D) Barcelona

**Resposta:__C__**

**31.** Per què el KPI "taxa de conversió de clients" és més adequat que "temps mitjà de càrrega de la web" per avaluar l'eficiència comercial després d'integrar CRM i ERP?

    A) Perquè el temps de càrrega de la web no té relació amb l'objectiu de mesurar l'eficiència comercial derivada de la integració CRM-ERP
    B) Perquè la web sempre triga més amb un CRM
    C) Perquè la conversió de clients no es pot mesurar
    D) Perquè el CRM no afecta les vendes

**Resposta:__A__**

**32.** SAP Business One, segons la teoria, està orientat principalment a:

    A) PIMES
    B) Grans empreses
    C) Administracions públiques
    D) Startups tecnològiques sense empleats

**Resposta:__A__**

**33.** Quina és la diferència pràctica principal entre un ERP vertical i un ERP horitzontal a l'hora de triar-lo per a una empresa?

    A) El vertical és sempre més barat
    B) L'horitzontal només serveix per a hospitals
    C) El vertical ofereix més profunditat funcional per a un sector concret però menys personalització general, mentre l'horitzontal és més genèric i flexible per a qualsevol sector
    D) No hi ha cap diferència real

**Resposta:__C__**
