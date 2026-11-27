# Activitat 2.5 — Actualització del sistema ERP-CRM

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

**Instal·lació utilitzada:** la de l’activitat 2.4 (carpeta `odoo_nou`), amb els contenidors `odoo_nou-odoo-1` i `odoo_nou-db-1` i la base de dades `odooNou`.

### 1. Backup previ

* **Acció/comanda executada:** còpia de seguretat de la base de dades abans de fer cap canvi, amb `pg_dump` (format personalitzat `-Fc`):

```powershell
docker exec -it odoo_nou-db-1 bash
pg_dump -U odoo -Fc odooNou > /tmp/backup.dump
exit
docker cp odoo_nou-db-1:/tmp/backup.dump .
dir backup.dump
```

* **Resultat obtingut:** el backup s’ha fet correctament, sense errors. Dins del contenidor `odoo_nou-db-1` s’ha creat `/tmp/backup.dump` amb `pg_dump`, i `docker cp` l’ha copiat a la carpeta `odoo_nou` (2,37 MB). La comanda `dir backup.dump` mostra el fitxer, de 2.373.905 bytes. Com explica la teoria, `pg_dump` només copia la base de dades, no el *filestore* (adjunts i imatges).
* **Captura de pantalla:**

<img src="imag/2-5-backup.png" alt="Backup de la base de dades amb pg_dump" width="800">

### 2. Actualitzar un mòdul ja instal·lat

**1. Dades creades abans d’actualitzar**

* **Acció:** al mòdul **Contactos** de la base de dades `odooNou` s’han creat dos contactes nous amb dades inventades: `Marta Soler` (`marta.soler@exemple.cat`, `+34 611 11 11 11`) i `Pere Vila` (`pere.vila@exemple.cat`, `+34 622 22 22 22`).
* **Resultat obtingut:** la llista de contactes mostra 5 contactes: *Administrator*, *Contacte de prova* (de l’activitat 2.4), *Marta Soler*, *My Company* i *Pere Vila*.
* **Captura de pantalla (abans):**

<img src="imag/2-5-dades-abans.png" alt="Dades creades abans d’actualitzar el mòdul" width="800">

**2. Actualització del mòdul des d’Apps**

* **Acció:** s’ha activat el mode desenvolupador (`http://localhost:8069/odoo/apps?debug=1`) i, a **Aplicaciones**, s’ha obert la fitxa del mòdul **Contactos** (instal·lat, nom tècnic `contacts`, versió 19.0.1.0) i s’ha clicat el botó **Actualizar**.
* **Resultat obtingut:** Odoo ha aplicat l’actualització i ha recarregat la fitxa del mòdul, que continua instal·lat (versió 19.0.1.0).
* **Captura de pantalla:**

Fitxa del mòdul amb el botó **Actualizar**, abans de prémer-lo:

<img src="imag/2-5-actualitzacio-modul.png" alt="Fitxa del mòdul Contactos amb el botó Actualizar" width="800">

Fitxa del mòdul després d’actualitzar-lo:

<img src="imag/2-5-actualitzacio-modul-despres.png" alt="Fitxa del mòdul Contactos després d’actualitzar" width="800">

**3. Comprovació després de l’actualització**

* **Resultat obtingut:** després d’actualitzar-lo, el mòdul Contactos continua funcionant: la llista de contactes mostra els mateixos 5 contactes (*Administrator*, *Contacte de prova*, *Marta Soler*, *My Company* i *Pere Vila*), amb els seus correus i telèfons. No s’ha perdut cap de les dades creades abans de l’actualització.
* **Captura de pantalla (després):**

<img src="imag/2-5-dades-despres.png" alt="Dades després d’actualitzar el mòdul" width="800">

### 3. Instal·lar un mòdul nou

* **Acció:** a **Aplicaciones** s’ha instal·lat el mòdul **Proyecto** (nom tècnic `project`), que encara no estava instal·lat, amb el botó **Activar**.
* **Resultat obtingut:** el mòdul s’ha instal·lat correctament: a la llista d’aplicacions apareix amb l’estat *Instalado* (versió 19.0.1.4). Juntament amb Proyecto, també ha quedat instal·lat el mòdul *Actividades pendientes* (`project_todo`), i els mòduls que ja hi havia (*Contactos* i *Conversaciones*) continuen instal·lats.
* **Captura de pantalla:**

<img src="imag/2-5-modul-nou.png" alt="Instal·lació del mòdul nou" width="800">

**Comprovació que no s’ha trencat cap funcionalitat existent:**

* **Acció:** a l’aplicació **Contactos** s’ha repetit un procés que ja funcionava abans: crear un contacte nou amb dades inventades (`Nora Pons`, `nora.pons@exemple.cat`, `+34 633 33 33 33`) i desar-lo.
* **Resultat obtingut:** Contactos continua funcionant amb normalitat després d’instal·lar el mòdul nou: el contacte nou s’ha desat i la llista en mostra 6 (*Administrator*, *Contacte de prova*, *Marta Soler*, *My Company*, *Nora Pons* i *Pere Vila*). No s’ha trencat cap funcionalitat existent.
* **Captura de pantalla:**

<img src="imag/2-5-comprovacio.png" alt="Comprovació que el sistema continua funcionant" width="800">

### 4. Reflexió

**Quina diferència hi ha entre actualitzar un mòdul i actualitzar la versió d'Odoo?**

Actualitzar un mòdul consisteix a aplicar a la base de dades els canvis del codi d’un mòdul concret (nous camps, vistes o dades per defecte) dins de la mateixa versió d’Odoo, i és un procés ràpid i de poc risc. Actualitzar la versió d’Odoo, per exemple de la 17 a la 18, és un canvi major de tot el sistema: poden canviar l’estructura de dades i l’API, i per això requereix un procés de migració.

**Quins riscos té actualitzar la versió major d'Odoo, i com es podrien mitigar?**

Els riscos principals són la pèrdua o la corrupció de dades, que mòduls propis o de tercers deixin de funcionar i que el sistema estigui aturat durant el procés. Es poden mitigar fent una còpia de seguretat de la base de dades abans de començar, provant primer la migració en un entorn de proves o preproducció, revisant el registre de canvis (*changelog*) per detectar incompatibilitats i planificant l’actualització en un moment de poca activitat.
