# Activitat 2.6 — Serveis d'accés al sistema ERP-CRM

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

### 1. Accés per xarxa local

* **Instal·lació utilitzada:** la instal·lació d’Odoo amb Docker de l’activitat 2.3 (bases de dades `AdriaPedro` i `technova`), que atén al port 8069 del PC amfitrió.
* **Acció/comanda executada:** accés compartit per la xarxa local, com a l’activitat 2.3: regla d’entrada al tallafoc de Windows per al port TCP 8069 (perfil privat) i ús de la IP del PC amfitrió, `192.168.18.129`. Des d’un altre dispositiu de la mateixa xarxa s’ha obert la URL:

```
http://192.168.18.129:8069
```

* **Resultat obtingut:** l’accés ha funcionat: des de l’altre dispositiu es veu el selector de bases de dades d’Odoo (`AdriaPedro` i `technova`). El navegador marca la connexió com a **«No segur»** perquè s’utilitza HTTP, sense xifrar.
* **Captura de pantalla:**

<img src="imag/2-6-acces-xarxa-local.png" alt="Accés a Odoo des d’un altre dispositiu de la xarxa local" width="800">

### 2. Usuari de tipus Portal

**1. Creació del contacte (client)**

* **Acció:** a l’aplicació **Contactos** de la base de dades `odooNou` s’ha creat un contacte nou de tipus *Individuo*: `Client Portal`, amb el correu `client.portal@exemple.cat` (dada inventada), que serà el seu usuari. S’ha desat el contacte.
* **Captura de pantalla:**

<img src="imag/2-6-contacte-client.png" alt="Contacte client nou" width="800">

**2. Accés al portal**

* **Acció:** des de la fitxa del contacte, amb l’engranatge (⚙) s’ha obert l’opció per concedir l’accés al portal. S’obre el quadre *Administración de acceso al portal*, amb el contacte `Client Portal` i el seu correu validat (marca verda), i s’ha clicat el botó **Otorgar acceso**.
* **Captura de pantalla:**

<img src="imag/2-6-acces-portal.png" alt="Concessió d’accés al portal" width="800">

**3. Contrasenya de l’usuari de portal**

* **Acció:** com que no hi ha cap servidor de correu configurat, l’usuari no rep el correu d’invitació. Per això, a **Ajustes → Usuarios y compañías → Usuarios** s’ha obert l’usuari `Client Portal` (marcat com a *Usuario externo*, en estat *Invitado*) i, a la pestanya **Seguridad**, s’ha fet servir el botó **Cambiar contraseña** per posar-li una contrasenya (dada inventada).
* **Captura de pantalla:**

<img src="imag/2-6-contrasenya-portal.png" alt="Canvi de contrasenya de l’usuari de portal" width="800">

**4. Accés amb l’usuari de portal i comparació amb un usuari intern**

* **Acció:** en una finestra privada del navegador s’ha obert `http://localhost:8069`, s’ha triat la base de dades `odooNou` i s’ha entrat amb el correu `client.portal@exemple.cat` i la contrasenya que s’hi ha posat. Després s’ha fet una captura de la vista d’un usuari intern (l’administrador).
* **Resultat obtingut (comparació):** l’**usuari de portal** només veu una pàgina web senzilla, *Mi cuenta* (`localhost:8069/my`), amb les seves dades de contacte i dues opcions: *Direcciones* i *Conexión & seguridad*. No té menú d’aplicacions ni accés a la part interna d’Odoo. L’**usuari intern**, en canvi, entra a l’entorn de treball d’Odoo, amb el menú d’aplicacions i aplicacions com *Conversaciones* (amb els seus canals), *Contactos*, *Proyecto* o *Ajustes*, i pot gestionar les dades de l’empresa segons els permisos que tingui.
* **Captura de pantalla (usuari de portal):**

<img src="imag/2-6-vista-portal.png" alt="Vista de l’usuari de portal" width="800">

* **Captura de pantalla (usuari intern):**

<img src="imag/2-6-vista-intern.png" alt="Vista d’un usuari intern" width="800">

**5. Casos d’ús d’un usuari de portal**

Un usuari de portal és un usuari extern, normalment un client o un proveïdor, que accedeix a Odoo amb un accés molt limitat. Serveix perquè els clients puguin consultar i seguir les seves pròpies comandes, pressupostos i factures (i, segons la configuració, acceptar-los o pagar-los en línia), veure l’estat dels projectes i tasques que els afecten, o fer el seguiment de les seves incidències, tot sense accedir a la part interna de l’ERP ni a les dades d’altres clients. Els proveïdors també poden consultar les seves comandes de compra. Així l’empresa estalvia enviar aquesta informació per correu i redueix la feina administrativa.

### 3. Accés extern segur (HTTPS)

**1. Per què no és recomanable exposar directament el port 8069 a internet**

Per defecte, Odoo atén pel port 8069 amb **HTTP**, sense xifrar, de manera que les contrasenyes i les sessions dels usuaris viatgen en text pla i qualsevol persona entre l’usuari i el servidor les podria interceptar. A més, exposar directament el servidor d’aplicació a internet el deixa sense cap capa de protecció davant d’escanejos, atacs de força bruta o vulnerabilitats conegudes. També hi ha el risc que quedin accessibles pàgines sensibles, com el gestor de bases de dades (`/web/database/manager`), que permet crear, copiar o esborrar bases de dades si la contrasenya mestra és feble.

**2. Elements que caldria afegir per exposar-lo de manera segura amb HTTPS**

* Un **proxy invers** (Nginx o Apache) al davant d’Odoo, que rebi les peticions als ports 80 i 443 i les reenviï internament al port 8069.
* Un **certificat SSL/TLS** (per exemple, de Let’s Encrypt) associat a un **nom de domini**, perquè la connexió estigui xifrada amb HTTPS, i una redirecció de HTTP a HTTPS.
* Un **tallafoc** que només deixi obert el port 443 (i el 80 per a la redirecció) i que mantingui el port 8069 tancat a l’exterior, accessible només des del proxy.
* Configuració d’Odoo adequada al proxy (`proxy_mode = True` a `odoo.conf`), contrasenyes fortes, i desactivar el gestor de bases de dades (`list_db = False`).

**3. Alternativa si no es vol exposar el servidor directament a internet**

Una **VPN** (xarxa privada virtual): el servidor no s’exposa a internet i els usuaris externs es connecten primer a la VPN de manera segura, de manera que accedeixen a Odoo com si fossin dins de la xarxa local de l’empresa.
