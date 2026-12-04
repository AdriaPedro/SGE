# Activitat 2.7 — Entorns de desenvolupament, proves i explotació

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

**Base de dades d’origen:** `odooNou` (instal·lació `odoo_nou` de l’activitat 2.4, amb dades: contactes i el mòdul Proyecto).

### 1. Crear els tres entorns

* **Acció:** des del **Gestor de bases de dades** d’Odoo (`http://localhost:8069/web/database/manager`) s’ha duplicat tres vegades la base de dades `odooNou` amb el botó **Duplicate**, introduint cada cop la **Master Password** i el nom nou: `odoonou_PROD` (la base de dades «real»), `odoonou_PRE` (còpia per a proves abans de passar canvis a producció) i `odoonou_DEV` (còpia per a desenvolupar i provar mòduls i configuracions noves).
* **Resultat obtingut:** les tres còpies s’han creat correctament, sense errors. El Database Manager mostra la base de dades original `odooNou` i les tres noves: `odoonou_DEV`, `odoonou_PRE` i `odoonou_PROD`.
* **Captura de pantalla:**

<img src="imag/2-7-database-manager.png" alt="Database Manager amb les tres bases de dades" width="800">

### 2. Provar un canvi a l'entorn de desenvolupament

* **Canvi realitzat:** instal·lació del mòdul **Ventas** (`sale_management`) a la base de dades `odoonou_DEV`.
* **Acció:** s’ha entrat a `odoonou_DEV` (amb el mode desenvolupador activat, perquè el nom de la base de dades es vegi a la part superior dreta) i, a **Aplicaciones**, s’ha cercat **Ventas** i s’ha clicat **Activar**.
* **Resultat obtingut:** el mòdul s’ha instal·lat correctament i l’aplicació Ventas funciona: s’obre la llista de **Presupuestos**, i a dalt a la dreta es veu que l’entorn és `odoonou_DEV`.
* **Captura de pantalla (entorn DEV amb el canvi):**

<img src="imag/2-7-dev-canvi.png" alt="Ventas instal·lat i funcionant a l’entorn DEV" width="800">

* **Verificació del funcionament a DEV:** a Ventas s’ha creat un pressupost de prova per al contacte `Marta Soler` (`S00001`, estat *Presupuesto*), i l’aplicació respon amb normalitat. A dalt a la dreta es veu que l’entorn és `odoonou_DEV`.
* **Captura de pantalla (pressupost creat a DEV):**

<img src="imag/2-7-dev-pressupost.png" alt="Pressupost creat a l’entorn DEV" width="800">

* **Comprovació que només afecta DEV:** s’ha entrat a `odoonou_PRE` i a `odoonou_PROD` i, a **Aplicaciones**, el mòdul **Ventas** encara **no** hi està instal·lat: apareix amb el botó **Activar**. El canvi només s’ha fet a l’entorn de desenvolupament.
* **Captura de pantalla (entorn PRE sense el canvi):**

<img src="imag/2-7-sense-canvi-pre.png" alt="Ventas sense instal·lar a l’entorn PRE" width="800">

* **Captura de pantalla (entorn PROD sense el canvi):**

<img src="imag/2-7-sense-canvi-prod.png" alt="Ventas sense instal·lar a l’entorn PROD" width="800">

### 3. Passar el canvi a preproducció i, finalment, a producció

**Preproducció (PRE)**

* **Acció:** a `odoonou_PRE` s’ha repetit el mateix canvi: instal·lació del mòdul **Ventas** des d’**Aplicaciones**. Per verificar-lo s’ha creat el mateix pressupost de prova per al contacte `Marta Soler`.
* **Resultat obtingut:** Ventas funciona correctament a l’entorn `odoonou_PRE`: el pressupost `S00001` apareix a la llista de *Presupuestos* en estat *Presupuesto*, sense errors.
* **Captura de pantalla:**

<img src="imag/2-7-pre-canvi.png" alt="Canvi aplicat i verificat a l’entorn PRE" width="800">

**Producció (PROD)**

* **Acció:** a `odoonou_PROD` s’ha aplicat el mateix canvi: instal·lació del mòdul **Ventas** des d’**Aplicaciones**, i comprovació amb el mateix pressupost de prova per al contacte `Marta Soler`.
* **Resultat obtingut:** Ventas funciona correctament a l’entorn `odoonou_PROD`: el pressupost `S00001` apareix a la llista de *Presupuestos* en estat *Presupuesto*, sense errors. Els tres entorns (DEV, PRE i PROD) tenen ara el mateix mòdul.
* **Captura de pantalla:**

<img src="imag/2-7-prod-canvi.png" alt="Canvi aplicat a l’entorn PROD" width="800">

### 4. Reflexió

**Quins avantatges té treballar amb DEV → PRE → PROD enfront de fer els canvis directament a producció? Exemple concret.**

Treballar amb DEV → PRE → PROD permet provar els canvis en còpies de la base de dades sense posar en risc les dades reals ni aturar l’empresa. A DEV es pot experimentar lliurement, i a PRE es comprova que el canvi funciona amb dades i configuració semblants a les de producció abans d’aplicar-lo definitivament. Així s’eviten errors, temps d’aturada i pèrdues de dades, i si alguna cosa falla només cal esborrar la còpia i tornar-la a crear. Un exemple concret: si s’instal·la directament a producció un mòdul que trenca la creació de factures, tota l’empresa es quedaria sense poder facturar; en un entorn de desenvolupament l’error es detecta i es descarta sense afectar cap client.
