# Activitat 2.8 — Verificació del funcionament i documentació d'incidències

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

### 1. Pla de proves

S'han triat quatre activitats: la 2.4, la 2.5, la 2.6 i la 2.7.

#### Fitxa de prova 1

* **Component/activitat provada:** activitat 2.4 — instal·lació nova d’Odoo amb Docker (carpeta `odoo_nou`).
* **Acció realitzada:** s’han aixecat els contenidors amb `docker compose up -d` a la carpeta `odoo_nou` i s’ha accedit a `http://localhost:8069` des del navegador.
* **Resultat esperat:** els contenidors `odoo` i `db` queden en marxa i Odoo és accessible des del navegador, amb el formulari de creació de la base de dades.
* **Resultat obtingut:** Docker ha creat la xarxa, els volums i els dos contenidors sense errors. `docker ps` mostra `odoo_nou-odoo-1` i `odoo_nou-db-1` en estat *Up*, amb Odoo al port 8069. S’ha pogut crear la base de dades `odooNou`, instal·lar el mòdul Contactos i crear un contacte de prova.
* **Correcte (Sí/No):** Sí

#### Fitxa de prova 2

* **Component/activitat provada:** activitat 2.5 — backup i actualització del sistema.
* **Acció realitzada:** s’ha fet un backup de la base de dades `odooNou` amb `pg_dump`, s’ha actualitzat el mòdul Contactos des d’**Aplicaciones** i s’ha instal·lat el mòdul nou Proyecto.
* **Resultat esperat:** el fitxer de backup es crea correctament, el mòdul s’actualitza sense perdre cap dada i, després d’instal·lar el mòdul nou, Contactos continua funcionant.
* **Resultat obtingut:** s’ha creat `backup.dump` (2.373.905 bytes). Abans i després d’actualitzar Contactos la llista mostrava els mateixos 5 contactes, amb tots els seus dades. Proyecto s’ha instal·lat (versió 19.0.1.4) i s’ha pogut crear un contacte nou (*Nora Pons*), de manera que no s’ha trencat cap funcionalitat existent.
* **Correcte (Sí/No):** Sí

#### Fitxa de prova 3

* **Component/activitat provada:** activitat 2.6 — usuari de tipus Portal.
* **Acció realitzada:** s’ha creat el contacte `Client Portal` amb correu, s’ha concedit l’accés al portal, s’hi ha posat una contrasenya des de **Ajustes → Usuarios y compañías → Usuarios** i s’ha entrat en una finestra privada del navegador.
* **Resultat esperat:** l’usuari de portal pot entrar però només veu un accés limitat, sense accedir a la part interna d’Odoo, a diferència d’un usuari intern.
* **Resultat obtingut:** l’usuari de portal entra a la pàgina *Mi cuenta* (`localhost:8069/my`), amb les opcions *Direcciones* i *Conexión & seguridad*, sense menú d’aplicacions. L’usuari intern (administrador) veu l’entorn de treball complet, amb aplicacions com *Conversaciones*.
* **Correcte (Sí/No):** Sí

#### Fitxa de prova 4

* **Component/activitat provada:** activitat 2.7 — entorns de desenvolupament, proves i producció (DEV, PRE i PROD).
* **Acció realitzada:** s’ha duplicat la base de dades `odooNou` des del Database Manager per crear `odoonou_DEV`, `odoonou_PRE` i `odoonou_PROD`, s’ha instal·lat el mòdul Ventas només a `odoonou_DEV` i s’ha comprovat l’estat dels altres dos entorns. Després s’ha instal·lat el mateix mòdul a PRE i a PROD.
* **Resultat esperat:** el canvi només afecta l’entorn on s’ha fet: PRE i PROD no tenen Ventas fins que s’hi aplica.
* **Resultat obtingut:** a DEV, Ventas funciona i es pot crear un pressupost. A PRE i a PROD, abans d’instal·lar-lo, Ventas apareixia amb el botó *Activar* (sense instal·lar). Un cop instal·lat a cada entorn, el pressupost de prova s’ha pogut crear sense errors.
* **Correcte (Sí/No):** Sí

### 2. Informe d'operacions realitzades

#### Operació 1

* **Operació:** instal·lació d’Odoo amb Docker i creació de la base de dades (activitat 2.4).
* **Acció/comanda executada:**

```powershell
docker compose up -d
docker ps
```

Accés a `http://localhost:8069` i creació de la base de dades `odooNou` amb el formulari de creació d’Odoo.
* **Resultat obtingut:** contenidors `odoo_nou-odoo-1` i `odoo_nou-db-1` en marxa, base de dades creada i mòdul Contactos instal·lat.
* **Data:** 24/11/2026

#### Operació 2

* **Operació:** còpia de seguretat de la base de dades (activitat 2.5).
* **Acció/comanda executada:**

```powershell
docker exec -it odoo_nou-db-1 bash
pg_dump -U odoo -Fc odooNou > /tmp/backup.dump
exit
docker cp odoo_nou-db-1:/tmp/backup.dump .
```

* **Resultat obtingut:** fitxer `backup.dump` de 2,37 MB creat a la carpeta `odoo_nou`.
* **Data:** 26/11/2026

#### Operació 3

* **Operació:** actualització del mòdul Contactos i instal·lació del mòdul Proyecto (activitat 2.5).
* **Acció/comanda executada:** activació del mode desenvolupador (`http://localhost:8069/odoo/apps?debug=1`), botó **Actualizar** a la fitxa del mòdul Contactos, i **Activar** al mòdul Proyecto des d’**Aplicaciones**.
* **Resultat obtingut:** mòdul actualitzat sense perdre dades i Proyecto instal·lat (versió 19.0.1.4), amb Contactos funcionant amb normalitat.
* **Data:** 27/11/2026

#### Operació 4

* **Operació:** creació d’un usuari de tipus Portal (activitat 2.6).
* **Acció/comanda executada:** creació del contacte `Client Portal`, opció per concedir l’accés al portal, canvi de contrasenya a **Ajustes → Usuarios y compañías → Usuarios**, i accés en una finestra privada del navegador.
* **Resultat obtingut:** l’usuari de portal accedeix a *Mi cuenta* (`/my`) amb un accés limitat, sense accés a la part interna d’Odoo.
* **Data:** 01/12/2026

#### Operació 5

* **Operació:** creació dels entorns DEV, PRE i PROD, i prova d’un canvi (activitat 2.7).
* **Acció/comanda executada:** duplicació de `odooNou` amb el botó **Duplicate** del Database Manager (`http://localhost:8069/web/database/manager`) per crear `odoonou_DEV`, `odoonou_PRE` i `odoonou_PROD`, i instal·lació del mòdul Ventas als tres entorns.
* **Resultat obtingut:** tres entorns independents; Ventas va quedar instal·lat primer a DEV (PRE i PROD encara sense el mòdul) i després a PRE i a PROD.
* **Data:** 01/12/2026 (creació dels entorns) i 04/12/2026 (instal·lació de Ventas)

### 3. Documentació d'una incidència

* **Data i hora:** 26/11/2026, cap a les 12:40 (hora aproximada).
* **Activitat/component afectat:** activitat 2.5 — Docker Desktop i contenidors de la instal·lació `odoo_nou` (abans de fer el backup).
* **Descripció del problema:** en executar `docker ps` a la carpeta `odoo_nou` per comprovar que els contenidors d’Odoo estaven en marxa abans de fer el backup, Docker no responia: no es podia connectar al motor, i per tant no es podia fer cap operació amb els contenidors.
* **Passos per reproduir-lo:**
  1. Tenir Docker Desktop aturat (o l’ordinador recentment engegat, sense iniciar Docker Desktop).
  2. Obrir PowerShell o el terminal de VS Code a la carpeta `odoo_nou`.
  3. Executar `docker ps`.
* **Missatge d'error / log:**

```
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine; check if the path is correct and if the daemon is running: open //./pipe/dockerDesktopLinuxEngine: El sistema no puede encontrar el archivo especificado.
```

<img src="imag/2-8-incidencia-docker.png" alt="Error de Docker en executar docker ps" width="800">

* **Causa detectada:** Docker Desktop no estava engegat, de manera que el motor de Docker (*daemon*) no estava en marxa i la comanda no trobava el seu canal de comunicació (`dockerDesktopLinuxEngine`).
* **Solució aplicada:** s’ha engegat Docker Desktop i s’ha esperat que el motor estigués en marxa. Després, `docker ps` ja funcionava i mostrava una llista buida, perquè els contenidors estaven aturats. S’han aixecat amb `docker compose up -d` des de la carpeta `odoo_nou`, i no s’ha perdut cap dada perquè les bases de dades són als volums de Docker. Per evitar-ho en el futur, convé comprovar que Docker Desktop està en marxa abans de treballar amb els contenidors.
