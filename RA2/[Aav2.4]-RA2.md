# Activitat 2.4 — Procés d'instal·lació documentat pas a pas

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

Instal·lació nova d'Odoo amb Docker, en una carpeta i un `docker-compose.yml` diferents dels de la instal·lació anterior.

---

## Fitxa 1

* **Pas:** Comprovació dels requisits previs (SO, Docker instal·lat i en marxa).
* **Acció/comanda executada:**

```powershell
Get-ComputerInfo -Property OsName,OsVersion
docker --version
docker compose version
docker ps
```

* **Resultat obtingut:** Sistema operatiu: Microsoft Windows 11 Home (versió 10.0.26300). Docker 29.9.3 (build 5457199) i Docker Compose v5.7.1, instal·lats i en marxa. `docker ps` mostra que ja hi ha una instal·lació d’Odoo en marxa, amb els contenidors `doker_2-odoo-1` (`odoo:19`, port 8069) i `doker_2-db-1` (`postgres:15`). Per tant, en aixecar la instal·lació nova caldrà evitar el conflicte del port 8069.
* **Captura de pantalla:**

<img src="imag/pas1-requisits.png" alt="Comprovació dels requisits previs" width="800">

---

## Fitxa 2

* **Pas:** Creació del fitxer `docker-compose.yml` (contenidors `odoo` i `db`) amb els volums `odoo-db-data` i `odoo-web-data`.
* **Acció/comanda executada:** creació de la carpeta `odoo_nou` (diferent de la instal·lació anterior, `doker_2`) i del fitxer `docker-compose.yml` al seu interior:

```powershell
mkdir odoo_nou
cd odoo_nou
notepad docker-compose.yml
```

Contingut del fitxer:

```yaml
services:
  odoo:
    image: odoo:19
    depends_on:
      - db
    ports:
      - "8069:8069"
    environment:
      - HOST=db
      - USER=odoo
      - PASSWORD=odoo
    volumes:
      - odoo-web-data:/var/lib/odoo
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=odoo
      - POSTGRES_DB=postgres
    volumes:
      - odoo-db-data:/var/lib/postgresql/data
volumes:
  odoo-db-data:
  odoo-web-data:
```

* **Resultat obtingut:** el fitxer `docker-compose.yml` s’ha creat correctament dins la carpeta `odoo_nou` (que també conté la carpeta `config`, preparada per al pas següent).

**Per a què serveix cada volum:**

* `odoo-db-data` (`/var/lib/postgresql/data`): guarda les bases de dades de PostgreSQL. Sense aquest volum, es perdrien totes les bases de dades en tornar a crear el contenidor `db`.
* `odoo-web-data` (`/var/lib/odoo`): guarda el *filestore* d’Odoo (imatges, logos i adjunts) i les sessions. Sense aquest volum, cada vegada que es torna a crear el contenidor `odoo` es perdrien imatges i adjunts, i Odoo tornaria a demanar l’Email i el Password.

* **Captura de pantalla:**

<img src="imag/pas2-docker-compose.png" alt="Fitxer docker-compose.yml" width="800">

---

## Fitxa 3

* **Pas:** Creació del fitxer `odoo.conf` i muntatge al `docker-compose.yml`.
* **Acció/comanda executada:**

1. Creació del fitxer `config/odoo.conf` (la contrasenya mestra és una dada inventada):

```powershell
notepad config\odoo.conf
```

```ini
[options]
admin_passwd = Mestra_2627
db_host = db
db_port = 5432
db_user = odoo
db_password = odoo
addons_path = /mnt/extra-addons
data_dir = /var/lib/odoo
```

2. Muntatge de la carpeta `config` al servei `odoo` del `docker-compose.yml`, afegint la línia `./config:/etc/odoo` a l’apartat `volumes`:

```yaml
    volumes:
      - ./config:/etc/odoo
      - odoo-web-data:/var/lib/odoo
```

* **Resultat obtingut:** el fitxer `odoo.conf` s’ha creat correctament dins la carpeta `config` (apareix com a «Archivo CONF»), i el `docker-compose.yml` ja té muntada la carpeta amb la línia `./config:/etc/odoo` al servei `odoo`.
* **Captura de pantalla:**

<img src="imag/pas3-odoo-conf.png" alt="Fitxer odoo.conf dins la carpeta config" width="800">

<img src="imag/pas3-docker-compose-config.png" alt="docker-compose.yml amb el muntatge de la carpeta config" width="800">

---

## Fitxa 4

* **Pas:** Aixecar els contenidors.
* **Acció/comanda executada:**

Abans de començar, s’havien aturat totes les instal·lacions anteriors de Docker (sense l’opció `-v`, que esborraria les bases de dades), perquè feien servir el mateix port 8069. Es comprova que no hi ha cap contenidor en marxa, s’aixeca la instal·lació nova i es torna a comprovar:

```powershell
cd <carpeta odoo_nou>
docker ps
docker compose up -d
docker ps
```

* **Resultat obtingut:** no ha donat cap error. El primer `docker ps` surt buit, de manera que el port 8069 està lliure. `docker compose up -d` ha creat la xarxa `odoo_nou_default` i els volums `odoo_nou_odoo-web-data` i `odoo_nou_odoo-db-data`, i ha iniciat els contenidors `odoo_nou-db-1` i `odoo_nou-odoo-1`. El segon `docker ps` mostra els dos contenidors en estat *Up* (imatges `postgres:15` i `odoo:19`), amb Odoo al port 8069.
* **Captura de pantalla:**

<img src="imag/pas4-docker-up.png" alt="Contenidors aixecats amb docker compose up -d" width="800">

---

## Fitxa 5

* **Pas:** Primer accés des del navegador i creació de la base de dades de l'empresa.
* **Acció/comanda executada:** accés des del navegador a `http://localhost:8069`, que mostra el formulari de creació de la base de dades (`/web/database/selector`). Camps emplenats:

| Camp | Valor |
| ----- | ----- |
| **Master Password** | `Mestra_2627` (dada inventada), la mateixa que `admin_passwd` de l’`odoo.conf` |
| **Database Name** | `odooNou` |
| **Email** | `2627_adria.pedro@iticbcn.cat` (usuari administrador) |
| **Password** | contrasenya de l’usuari administrador (dada inventada, no es mostra) |
| **Language** | Spanish / Español |
| **Country** | Spain |
| **Demo Data** | sense marcar |

Després es prem **Create database**.

* **Resultat obtingut:** la base de dades `odooNou` s’ha creat correctament, sense errors. S’ha pogut entrar a Odoo amb l’usuari i la contrasenya de l’administrador, i es mostra la pantalla d’**Aplicacions** (`localhost:8069/odoo/apps`), amb la llista d’aplicacions disponibles per activar.
* **Captura de pantalla:**

<img src="imag/pas5-creacio-bd.png" alt="Formulari de creació de la base de dades" width="800">

<img src="imag/pas5-odoo-iniciat.png" alt="Odoo iniciat, pantalla d’Aplicacions" width="800">

---

## Fitxa 6

* **Pas:** Instal·lació d'un primer mòdul (Contactes).
* **Acció/comanda executada:** a la pantalla d’**Aplicacions**, cerca de «Contactos» al cercador i clic al botó **Activar**.
* **Resultat obtingut:** el mòdul **Contactos** s’ha instal·lat correctament. Després de prémer **Activar**, Odoo carrega l’aplicació Contactos (`localhost:8069/odoo/contacts`), on es veuen els dos contactes que es creen per defecte: l’usuari *Administrator* i l’empresa *My Company*.
* **Captura de pantalla:**

Fitxa del mòdul abans de l’activació:

<img src="imag/pas6-modul-contactes.png" alt="Fitxa del mòdul Contactos amb el botó Activar" width="800">

Mòdul instal·lat i aplicació Contactos oberta:

<img src="imag/pas6-contactes-instal-lat.png" alt="Aplicació Contactos oberta un cop instal·lat el mòdul" width="800">

---

## Fitxa 7

* **Pas:** Comprovació que tot funciona: crear un registre de prova (un contacte).
* **Acció/comanda executada:** a l’aplicació **Contactos**, clic a **Nuevo** i creació d’un contacte amb dades inventades: nom `Contacte de prova`, correu `prova@exemple.cat` i telèfon `600 000 000`. Desat del contacte i recàrrega de la pàgina (F5) per comprovar que les dades es conserven.
* **Resultat obtingut:** el contacte s’ha creat correctament (el registre mostra el missatge «Contacto creado») i, després de recarregar la pàgina, apareix a la llista de contactes amb el seu correu i el telèfon (`+34 600 00 00 00`). Això confirma que Odoo desa i recupera les dades de la base de dades PostgreSQL sense errors.
* **Captura de pantalla:**

Contacte de prova creat:

<img src="imag/pas7-contacte-prova.png" alt="Contacte de prova creat" width="800">

Llista de contactes després de recarregar la pàgina:

<img src="imag/pas7-llista-contactes.png" alt="Llista de contactes amb el contacte de prova" width="800">
