# Examen pràctic RA1 — Identificació de sistemes ERP-CRM

## MÒDUL: Sistemes de Gestió Empresarial

RA1: Identifica sistemes de planificació de recursos empresarials i de gestió de relacions amb clients (ERP-CRM) reconeixent-ne les característiques i verificant la configuració del sistema informàtic.

## INSTRUCCIONS

 - Durada: **1 hora**.
 - Examen individual i sense apunts.
 - **Totes les respostes s'han de justificar.** Una resposta correcta sense justificació no puntua.
 - Les justificacions han de ser breus (1-3 línies), però han de fer servir els conceptes treballats a classe.
 - Puntuació total: **100 punts**.
 - **Obligatòri** l'ús d'OBS Studio per grabar tota la sessió de l'examen (test i pràctic).

| Pregunta |Puntuació | Temps orientatiu |
| :---- | :----: | :----: |
| 1. Classificació d'empreses | 25 | 15 min |
| 2. Tipus de programari empresarial i mòduls | 15 | 8 min |
| 3. Models de desplegament i llicències | 20 | 10 min |
| 4. Arquitectura, escalat i verificació | 20 | 12 min |
| 5. Cas integral: anàlisi d'una proposta | 20 | 15 min |

---

## PREGUNTA 1 — Classificació d'empreses (25 punts)

Llegeix la descripció d'aquestes cinc empreses:

**A) Bicicletes Pep Soler**
En Pep és l'únic propietari d'una botiga i taller de bicicletes a Vic. Té 3 treballadors i factura uns 280.000 € l'any. Els seus clients són particulars del poble.

**B) Fruites del Segrià SCCL**
38 socis treballadors que cultiven i cullen préssecs i pomes. Els socis prenen les decisions en assemblea i es reparteixen els beneficis segons la seva participació. Venen tota la producció a cadenes de supermercats de tot l'Estat. Volum de negoci: 7 M€. Balanç: 5 M€.

**C) Metal·lúrgica del Ripollès SA**
Fabrica peces d'acer per a fabricants de cotxes d'Espanya, França i Alemanya. Té 46 treballadors, un volum de negoci de 14 M€ i un balanç de 12 M€. El capital està dividit en accions en mans d'inversors privats.

**D) Aigües del Penedès SA**
Gestiona el subministrament d'aigua a les llars de 12 municipis de la comarca. El 55% del capital és del Consell Comarcal i el 45% d'una empresa privada, que cobra dividends cada any. Té 120 treballadors i factura 22 M€.

**E) Associació Rebost Solidari del Raval**
Recull aliments i els reparteix a famílies vulnerables del barri del Raval (Barcelona). Té 7 treballadors contractats i 40 voluntaris. Es finança amb donacions i subvencions, i tot el que ingressa es reinverteix en l'activitat.

**1.a)** (1,5 p) Omple la taula classificant cada empresa segons tots els criteris treballats. Si algun criteri no és aplicable o és dubtós, indica-ho i justifica-ho a l'apartat 1.d.

| Empresa | Sector | Mida | Propietat del capital | Àmbit | Destí dels beneficis | Forma jurídica | Model de negoci (B2B, B2C...) |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| A |secundari |microempresa |el Pep (l'unic propietari) |privat | | |B2C |
| B |primari |petita |dels socis |privat | |SCCL |B2B |
| C |secundari |mitjana |els inversors privats |privat | |SA |dubtos |
| D |terciari |gran |entre el consell comarcal i l'empresa privada |mixte | |SA |G2C |
| E |terciari |dubtos |ningu |public |no hi ha veneficis | |C2C |

**1.b)** Si només mirem el nombre de treballadors, l'empresa **C** seria petita. Quina mida li correspon realment? Justifica-ho amb la regla que s'aplica per determinar la mida d'una empresa.

**Resposta:** Realment seria mitjana, perque son uns 40 treballador, pero els dos altres ambits que son el capital i el balans ecconomic estan a mitjana, i com dos dels tres casos superan podem dir que es mitjana i no petita.

<br><br><br>

**1.c)** Per què és important per a una empresa saber en quina categoria de mida es troba? Dona dos motius.

**Resposta:**un dels motius es per saber quants delegats sindicals necesita li corresponen a la empresa, i l'altre motiu es al moment de rebre ajudes del estat.

<br><br>

**1.d)** Quina de les cinc empreses t'ha costat més de classificar? En quin criteri i per què? Justifica la decisió que has pres.

**Resposta:** la que mes m'a costat de classificar a sigut la E ja que al se una empresa sense anima de lucre portada en la majoria de voluntaris que no tenen un sou, no he pogut o no he sapigut posar la majoria de items, i els que he posat dubto perque no crec que sigui C2C perque no es un particular qui fa el servei pero no sabria si comptaro com a empresa.

tambe hi ha algunes coses que he dubtat al posar en altres exemples com en el cas dels automovils que no he pogut posar el model de negosi perque no het diu si son empreses del sector dels automovils situades a aquells paisos o lli ven al propi pais, i com no ho especifica no donem res per suposat.

<br><br><br>

---

## PREGUNTA 2 — Tipus de programari empresarial i mòduls d'un ERP (15 punts)

**2.a)** Indica quin tipus de programari empresarial fa servir cada empresa (*aplicacions genèriques, programari a mida, programari estàndard* o *ERP*) i justifica-ho:

1. Una gestoria de 4 persones ho gestiona tot amb Excel, Word i Gmail.
2. Un laboratori va encarregar a una consultora un programa fet expressament per al seu procés de control de qualitat. Fa 14 mesos que hi treballen i encara apareixen errors. Cada canvi que demanen té un cost elevat.
3. Una botiga fa servir un programa de facturació, un altre per a les nòmines i un altre per a l'estoc, cadascun d'un fabricant diferent. Cada setmana algú ha de copiar dades d'un programa a l'altre manualment.
4. A una distribuïdora, quan un comercial registra una venda, l'estoc del magatzem i la comptabilitat s'actualitzen automàticament.

| Cas | Tipus de programari | Justificació |
| :---- | :---- | :---- |
| 1 |aplicacions generiques |treballan amb aplicacions separades |
| 2 |programari a mida |tenen una aplicacio feta a mida que falla perque esta feta especialment per a ells |
| 3 |Programari generic |es programari generic i no un ERP perque no esta tot implementat en en mateix lloc i no comparteixen ni fabricant ni base de dades. |
| 4 |Un ERP |Tot el sistema esta interrelacionat |

**2.b)** Quina característica tècnica d'un ERP fa possible el que passa al cas 4?

**Resposta:** La interconectivitat entre diferents sectors de l'empresa, perque quan un canvia la resta ho fan amb aquell valor.

<br><br>

**2.c)** Una cadena de 3 fleques amb un obrador propi on es fa tot el pa vol implantar un ERP. Tria **4 mòduls** que necessitaria i explica per a què faria servir cadascun **en aquest negoci concret**.

**Resposta:** Els moduls serien: un per a stock, per poder controlar la quantitat de materies primes es tenen, quen i de quin tipos hi ha a cada fleca etc..
un altre seria un modul de facturacio, per poder controlar ingresos i despeses.
el tercer seria per RRHH per veure a qui tinc contractat a cada fleca, a qui tinc a l'obrador, per controlar torns vaixes etc...
i per ultim un modul de marquting, on es pogesin fer projectes de promocio de les fleques i dels seus productes.

<br><br><br><br>

---

## PREGUNTA 3 — Models de desplegament i llicències (20 punts)

**3.a)** Per a cada empresa, tria el model de desplegament més adequat (*on-premise, IaaS, PaaS* o *SaaS*) i justifica-ho. Cada model s'ha de fer servir **una sola vegada**.

1. Una gestoria de 8 persones sense cap informàtic. Volen accedir a l'ERP des de casa i pagar una quota mensual per usuari.
2. Una empresa de desenvolupament vol desplegar Odoo amb uns mòduls propis que ha programat. Volen centrar-se en el codi i no haver de gestionar ni el sistema operatiu ni els servidors.
3. Una empresa té un equip de sistemes que vol control total sobre el sistema operatiu i sobre la configuració de PostgreSQL. No vol comprar ni mantenir servidors físics.
4. Un hospital té l'obligació que les dades dels pacients no surtin de les seves instal·lacions i disposa d'un CPD propi amb personal tècnic.

| Cas | Model | Justificació |
| :---- | :---- | :---- |
| 1 |SAAS |no hi ha ningun informatic, es millor que deleguin aquesta tasca |
| 2 |IAAS |l'unic del que no volen preocupare es del servidor aixi que sols delegan aixo. |
| 3 |on-premise| |
| 4 |PAAS |sols volen tenir control sobre les dades dels paciens i sobre el personal medic |

**3.b)** Completa la taula indicant qui gestiona cada element, el **client** o el **proveïdor**:

| Element | IaaS | PaaS | SaaS |
| :---- | :---- | :---- | :---- |
| Aplicació (ERP) |C |C |P |
| Sistema operatiu |C |P |P |
| Servidors / virtualització |P |P |P |

**3.c)** El gerent d'una PIME diu: *"Odoo Community té llicència de codi obert, per tant implantar-lo a la nostra empresa no ens costarà res."* És correcte? Raona-ho i indica quins costos hauria de tenir en compte.

**Resposta:**

<br><br><br>

---

## PREGUNTA 4 — Arquitectura, escalat i verificació de la instal·lació (20 punts)

**Logística Montseny SL** va instal·lar fa 10 anys un ERP als ordinadors de les oficines. Cada ordinador té el programa instal·lat i es connecta directament a una base de dades central que conté també la lògica de negoci. Ara l'empresa té 80 treballadors i 15 comercials que treballen fora de l'oficina amb el mòbil. El sistema va molt lent i, quan el servidor cau, tota l'empresa s'atura.

**4.a)**  Quina arquitectura té l'ERP actual? Justifica-ho.

**Resposta:** te una arquitectura de nivells 2. Perque tenen acces directe a la logica d'empresa, i segurament quan la van montar era una empressa mes petita i no necessitaven tant.

<br><br>

**4.b)**  Dona **dues raons** per les quals aquesta arquitectura ja no és adequada per a Logística Montseny.

**Resposta:** ja no es la correcte, Un perque hi ha molta gent podent entrar a la logica del programa i podent tocar dades que potser no ha de tocar, i l'altre es per que al haver crescut se li queda petit el ERP i necesita algo mes potent.

<br><br>

**4.c)** Proposa una nova arquitectura i descriu què hi hauria a cada capa **en el cas d'aquesta empresa**.

**Resposta:** la arquitectura mes utilitzada es la de tres capes ja que permetiria que la gent es conectes des de fora de la feina i fes gestions mes segures des del seu dispositiu movil.

<br><br><br>

**4.d)** El responsable d'informàtica proposa *"comprar més RAM i una CPU més potent per al servidor"*.
 - Quin tipus d'escalat és?
 - Resoldria el problema de la lentitud? I el de *"quan el servidor cau, tota l'empresa s'atura"*?
 - Quin tipus d'escalat proposaries a mitjà termini i quin inconvenient té?

**Resposta:** es un escalat vertical, i resoldria el problema de lentitut pero no el problema de que quan tot es cau l'empresa es para perque amb l'ERP que tenen aixo no es problema de la potencia del servidor, jo proposaria fer un aument de la ram i la CPU mentres es van fen trevall de millora al ERP per donarli millor covertura a l'empresa.

<br><br><br><br>

**4.e)** Abans d'instal·lar Odoo al nou servidor, un tècnic ha executat aquestes comandes. El fabricant demana com a mínim **Python 3.10**, **PostgreSQL instal·lat** i **10 GB lliures** en disc, i els ports **5432** i **8069** lliures.

```
$ cat /etc/os-release | grep PRETTY
PRETTY_NAME="Ubuntu 24.04.1 LTS"

$ python3 --version
Python 3.12.3

$ psql --version
Command 'psql' not found, but can be installed with:
sudo apt install postgresql-client-common

$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        50G   48G  2,0G  96% /

$ sudo lsof -i :5432

$ sudo lsof -i :8069
COMMAND  PID  USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
python3 2210 jordi    3u  IPv4  41237      0t0  TCP *:8069 (LISTEN)
```

1. Omple el checklist:

| Requisit | Valor obtingut | Compleix (Sí/No) |
| :---- | :---- | :---- |
| Sistema operatiu |Ubuntu 24.04.1 LTS |SI |
| Versió de Python |Python 3.12.3 |Si |
| PostgreSQL instal·lat/versió |Command 'psql' not found, but can be installed with: sudo apt install postgresql-client-common |No |
| Espai lliure en disc |Surten 2Gb lliures |No |
| Port 5432 lliure |no hi ha res perque esta lliure |Si |
| Port 8069 lliure |Surt que esta escoltant aixi que no esta lliure |No |

2. Tria **una** de les incidències detectades i documenta-la amb aquests camps: *descripció del problema, missatge d'error o evidència, causa detectada i solució proposada*.

**Resposta:** Descripcio del probleme: No esta instalat PostgrreSQL.<br>
missatge d'error: Command 'psql' not found, but can be installed with: sudo apt install postgresql-client-common<br>
Causa detectada: falta de SGBD per instalar odoo<br>
solucio proposada: realitzar la instalacio de PostgreSQL.

<br><br><br><br>

---

## PREGUNTA 5 — Cas integral: anàlisi d'una proposta (20 punts)

**VetCare Catalunya SL** és una cadena de 6 clíniques veterinàries repartides per Catalunya. Té 70 treballadors, un volum de negoci de 12 M€ i un balanç de 9 M€. A les clíniques es fan visites, operacions i vacunacions, i cada clínica té una petita botiga on es venen pinsos i medicaments. Cal guardar l'historial clínic de cada animal i enviar recordatoris de vacunes als propietaris.

Actualment cada clínica fa servir un programa diferent per a les visites, dues clíniques encara guarden els historials en paper, les nòmines es fan amb Excel i la comptabilitat la porta una gestoria externa.

Una consultora els ha fet aquesta proposta:

> 1. *"Com que el vostre balanç és inferior a 10 M€, sou una petita empresa i podeu optar a ajudes per a petites empreses."*
> 2. *"Us recomanem un ERP vertical genèric com Odoo, que s'adapta a qualsevol sector."*
> 3. *"L'instal·larem amb MySQL, que és el SGBD que coneix el nostre equip."*
> 4. *"Muntarem una arquitectura de 2 capes, que és la més robusta per a empreses amb diverses seus i molts usuaris."*
> 5. *"El contractareu en mode SaaS, així el vostre informàtic podrà actualitzar el sistema operatiu del servidor quan ho cregui convenient."*
> 6. *"L'ERP és tan intuïtiu que no caldrà fer cap formació: el personal s'hi adaptarà sol."*

**5.a)** Detecta i corregeix **com a mínim 4 errors** de la proposta. Per a cada error, explica per què és incorrecte i què seria correcte.

**Resposta:** el primer error es que no son una microempresa perque superen els varems per considerarse microempres. el segon error es que si contracten un saas l'informatic no podra tocar res del programa que s'hagi fet, el tercer error es que tothom necesitaria formacio en l'ERP perque sacostumesin a ferlo servir, i lultim error es fer una arquitectura de dos capes per que al ser varies cliniques amb molta gent treballant no es la convencio correcte per treballar.

<br><br><br><br><br><br>

**5.b)** Per a VetCare, és millor un ERP **vertical** o un d'**horitzontal**? Dona un avantatge i un inconvenient de cada opció **aplicats a aquest cas** i pren una decisió justificada.

**Resposta:** horizontal perque la escalavilitat a futur costara menys d'implementar

<br><br><br><br>

**5.c)** Amb un CRM n'hi hauria prou? Indica quines necessitats de VetCare cobriria un CRM i quines no.

**Resposta:** un CRM sols cubriria la part dels client una veterinaria necesita moltes coses mes que fer per reslacionarse aixi que no seria suficient fer sols el CRM

<br><br><br>

**5.d)** Identifica **3 reptes** concrets que trobarà VetCare en implantar l'ERP (de tipus diferents) i proposa una mesura per a cadascun.

**Resposta:** un dels reptes seria passar totes les dades del sistema antic al nou, un altre repte seeria formar als treballador, i l'ultim repte seria que els metges e infermes entenguesin el perque del nou funcionament

<br><br><br><br>

**5.e)** Proposa **un indicador (KPI)** que permeti demostrar a la direcció, al cap d'un any, que l'ERP ha millorat el funcionament de l'empresa. Justifica per què és un bon indicador.

**Resposta:** la trasabilitat del pacients, perque gracies al ERP podries tenir millor endresades les dades dels pacients, quinas medicines estan prenent i qui els ha ates.

<br><br>
