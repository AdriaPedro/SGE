# Activitat 2.3 — Tipus d'instal·lació d'un ERP-CRM

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## RECURSOS

- Teoria RA2

## CONDICIONS DE TREBALL

- Treball individual.
- Entregar al Moodle l'enllaç del github.
- Github:
    - Treballar en el mateix repositori de la **RA1**.
    - Treballar en la branca **ra2**.
    - En acabar l'activitat, fusionar la branca **ra2** a la branca **main** del github.

## AVALUACIÓ

- Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
- Condicions per a **Apte**:
    - 100% de l'activitat demanada.
    - Entregar l'activitat a la data indicada.
    - Treballar amb branca i l'ús de commits.
- Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

### 1. Comparativa teòrica

|Tipus|Descripció breu|Avantatges|Inconvenients|Exemple d'ús típic|
|---|---|---|---|---|
|Monolloc|Tota l’aplicació (interfície, lògica de negoci i base de dades) s’instal·la en un únic equip, i només aquest equip hi pot accedir. Adequada per a autònoms o microempreses amb un únic lloc de treball.|Instal·lació senzilla i barata. No cal xarxa ni servidor dedicat. Control total de les dades. Funciona sense connexió a internet.|Només pot treballar una persona, des d’un únic equip. No hi ha accés remot. Si l’equip falla es poden perdre les dades si no hi ha còpies de seguretat. Poc escalable.|Un autònom o una microempresa amb un sol lloc de treball; o un Odoo local per practicar.|
|Client-servidor|El sistema s’instal·la en un servidor central (que allotja la base de dades i, sovint, la lògica de negoci) i els usuaris hi accedeixen des de diferents equips client de la xarxa local (LAN). Permet treball multiusuari i centralitza la informació.|Treball multiusuari simultani. Informació centralitzada, amb còpies de seguretat i seguretat gestionades en un sol lloc. No depèn d’internet per treballar. L’empresa controla les seves dades.|Cal un servidor i personal tècnic que el mantingui. Accés limitat a la xarxa local, i per accedir des de fora cal una VPN. Si cau el servidor, ningú pot treballar.|Una pime amb una oficina on diversos empleats (vendes, compres, administració) treballen amb l’ERP des dels seus ordinadors.|
|Al núvol|El sistema s’allotja en servidors externs i s’hi accedeix via internet des de qualsevol lloc amb un navegador. Redueix la necessitat d’infraestructura pròpia i facilita l’accés remot i l’escalabilitat.|Accés des de qualsevol lloc i dispositiu. No cal infraestructura pròpia. Actualitzacions i manteniment a càrrec del proveïdor. Fàcil d’escalar. Poca inversió inicial.|Depèn de la connexió a internet. Cost recurrent (subscripció o hosting). Menys control sobre les dades i dependència del proveïdor. Cal vigilar la privacitat i la seguretat (p. ex. RGPD).|Una empresa amb teletreball o diverses seus que utilitza Odoo Online (SaaS) o un Odoo allotjat en un proveïdor de núvol.|

### 2. Identificació de la vostra instal·lació actual

La instal·lació d'Odoo amb Docker que heu fet servir durant el curs (contenidor `odoo` + contenidor `db`, accessible des del vostre navegador):

**1. A quin dels tres tipus s'assembla més? Justifiqueu-ho.**

S’assembla més a una instal·lació **monolloc**. Tot el sistema funciona en un únic ordinador: el contenidor `odoo` (interfície i lògica de negoci) i el contenidor `db` amb PostgreSQL (base de dades) s’executen a la mateixa màquina. Només s’hi accedeix des d’aquest mateix equip, amb el navegador a `localhost:8069`, i el tallafoc no permet l’entrada d’altres dispositius. Que Odoo i PostgreSQL estiguin en dos contenidors diferents és una separació lògica, però no físicament: tots dos són al mateix equip, de manera que no és una instal·lació client-servidor.

**2. Quins elements farien que fos "al núvol" de veritat (en lloc de local)?**

- Que els contenidors s’executessin en **servidors externs** (un proveïdor de núvol com AWS, Azure o Google Cloud, un VPS, o directament Odoo Online/Odoo.sh) i no en el nostre ordinador.
- Una **IP pública o un nom de domini**, perquè s’hi pugui accedir des d’internet i no només des de `localhost` o la xarxa local.
- Accés via **HTTPS**, amb un servidor web com a proxy invers (Nginx o Apache) i un certificat SSL/TLS, en lloc d’HTTP pel port 8069.
- Que el servidor estigui **sempre encès** i es gestionin al núvol les còpies de seguretat, les actualitzacions i els recursos escalables (CPU, RAM i disc).

### 3. Passar de Monolloc a Client-servidor

**1. Passos per compartir l'accés a l'Odoo a través de la xarxa local**

- **Sistema operatiu del PC amfitrió:** Windows
- **Perfil de xarxa:** privat (necessari perquè el tallafoc deixi passar la connexió).
- **Regla d’entrada al tallafoc** per al port 8069 (TCP, acció permetre, perfil privat), creada amb la comanda següent en PowerShell com a administrador:

powershell

```powershell
New-NetFirewallRule -DisplayName "Odoo 8069" -Direction Inbound -Protocol TCP -LocalPort 8069 -Action Allow -Profile Private
```

![](Sistemas_de_Gestio_Empresarial/SGE/RA2/imag/Regla-tallafoc.png)

- **IP del PC amfitrió** (obtinguda amb `ipconfig`, línia _Adreça IPv4_): `192.168.18.129`
- **Port d’Odoo:** 8069

**2. Comprovació des d’un altre dispositiu de la mateixa xarxa**

- **Dispositiu utilitzat:** **El Meu telefon movil**
- **Xarxa utilitzada:** Wi-Fi del centre
- **URL utilitzada:** `http://192.168.18.129:8069`

![](Sistemas_de_Gestio_Empresarial/SGE/RA2/imag/Captura_odoo.jpeg)

**3. Per què la instal·lació ha passat de monolloc a client-servidor**

Abans, Odoo només era accessible des de `localhost`, és a dir, des de l’equip on s’executa, i el tallafoc bloquejava les connexions d’entrada. Era per tant una instal·lació **monolloc**. Després d’obrir el port 8069 al tallafoc i d’accedir amb la IP del PC, aquest equip fa de **servidor**: allotja la base de dades PostgreSQL i la lògica d’Odoo i les atén a la xarxa local. L’altre dispositiu només necessita un navegador, així que fa de **client**. Ara varis usuaris poden treballar a la vegada des de diferents equips de la LAN sobre les mateixes dades centralitzades, i això és el que defineix una instal·lació **client-servidor**.

## Com entregar-ho

La taula comparativa (apartat 1), les respostes de l'apartat 2, i una captura de l'accés des de l'altre dispositiu de l'apartat 3 (`captures/acces-altre-dispositiu.png`).