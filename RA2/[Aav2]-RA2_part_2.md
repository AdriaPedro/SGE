# **Activitat 2.2 - Implantació d’Odoo a Technova**

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

> Les dades que no s’indiquen a l’enunciat (preus, dades fiscals, adreces, etc.) són inventades i s’indiquen amb el text **(dada inventada)**.

---

# **3. Tasques a realitzar**

## **Dades inventades utilitzades**

**Clients i proveïdors:**

|Nom|Adreça|CIF|Correu|Telèfon|
|---|---|---|---|---|
|Escola Digital BCN (client)|C/ Diputació 220, 08011 Barcelona (dada inventada)|B08123457 (dada inventada)|[administracio@escoladigitalbcn.cat](mailto:administracio@escoladigitalbcn.cat) (dada inventada)|932000111 (dada inventada)|
|FinanCorp (client)|Passeig de Gràcia 50, 08007 Barcelona (dada inventada)|A08234569 (dada inventada)|[info@financorp.com](mailto:info@financorp.com) (dada inventada)|933000222 (dada inventada)|
|CloudWare (proveïdor)|C/ Tuset 12, 08006 Barcelona (dada inventada)|B08345670 (dada inventada)|[comercial@cloudware.com](mailto:comercial@cloudware.com) (dada inventada)|934000333 (dada inventada)|
|HardTech (proveïdor)|C/ 4 núm. 20, Zona Franca, 08040 Barcelona (dada inventada)|B08456782 (dada inventada)|[vendes@hardtech.com](mailto:vendes@hardtech.com) (dada inventada)|935000444 (dada inventada)|

**Serveis i productes (tots de tipus Servei, IVA 21 %):**

|Servei|Preu (sense IVA)|Unitat|
|---|---|---|
|Llicència Software Pro|1.200,00 € (dada inventada)|Unitat|
|Pack de manteniment anual|450,00 € (dada inventada)|Unitat|
|Suport tècnic per hores|60,00 € (dada inventada)|Hora|
|Desenvolupament de software a mida|75,00 € (dada inventada)|Hora|
|Hosting anual premium (compra)|960,00 € de cost (dada inventada)|Unitat|

---

## **3.1 Configuració inicial**

S’ha creat una nova base de dades a Odoo anomenada **technova** i s’ha configurat l’empresa amb les dades de l’enunciat:

1. _Configuració → Usuaris i empreses → Empreses_ (o _Configuració → General → Empreses → Actualitzar informació_).
2. Dades introduïdes:
    - **Nom:** TechNova Solutions
    - **Adreça:** C/ Aragó 155, Barcelona
    - **País:** Espanya
    - **CIF (Tax ID):** B12345678
    - **Correu:** [info@technova.com](mailto:info@technova.com)
    - **Telèfon:** 931234567
3. Moneda: euro (EUR).

---

## **3.2 Configuració del sistema**

### Mòduls instal·lats

|Mòdul|Per a què serveix|
|---|---|
|**Contactes**|Gestió de clients i proveïdors|
|**Vendes**|Pressupostos i comandes de venda|
|**Compres**|Sol·licituds de pressupost i comandes de compra|
|**Facturació**|Factures de client i de proveïdor, i registre de pagaments|
|**Projecte**|Projectes i tasques|
|**Fulls d’hores**|Control de les hores, per als serveis que es venen per hores|

Per als serveis per hores s’ha activat l’opció d’unitats de mesura (_Vendes → Configuració → Unitats de mesura_) per poder vendre en **Hores**.

### Usuaris creats i permisos

Només 4 treballadors necessiten accés a Odoo. Es creen a _Configuració → Usuaris i empreses → Usuaris_, assignant els permisos a la pestanya _Drets d’accés_.

|Usuari|Rol|Permisos|Per què|
|---|---|---|---|
|**Laura Martínez**|Directora|Vendes: Administrador · Compres: Administrador · Facturació: Administrador de facturació · Projecte: Usuari|Supervisa tota l’activitat econòmica: aprova compres, valida factures i registra pagaments.|
|**Júlia Serra**|Comercial|Vendes: Usuari (només documents propis)|Crea pressupostos i comandes per als clients. No necessita veure vendes d’altres ni compres ni facturació.|
|**Marc Vidal**|CTO|Projecte: Administrador · Fulls d’hores: Administrador · Configuració (administració del sistema)|Gestiona els projectes i els equips tècnics i, per perfil tècnic, administra la configuració d’Odoo.|
|**Clara Benet**|Desenvolupadora Backend|Projecte: Usuari · Fulls d’hores: Usuari (només els seus)|Rep tasques de desenvolupament i imputa hores. No ha de veure dades econòmiques.|

**Justificació de l’elecció:** s’han triat aquests 4 perfils perquè cobreixen els quatre processos que s’han de gestionar: direcció i administració (Laura), vendes (Júlia), projectes i administració del sistema (Marc) i execució tècnica de les tasques (Clara). S’ha aplicat el **principi de mínim privilegi**: cada persona només té els permisos necessaris per a la seva feina, i només la direcció té accés complet a compres i facturació. La resta de la plantilla (Pau Ferrer, David Romero, Oriol Casellas, Núria Pons, Jordi Riera i Eva Soler) no necessita accés a Odoo de moment, i es podrà afegir més endavant si cal.

**Lliurable:**

<img src="Pasted%20image%2020261115215857.png" alt="Captura dels mòduls instal·lats" width="800">

---

## **3.3 Operacions de venda**

**Productes creats** (_Vendes → Productes → Nou_): tipus _Servei_, amb el preu de la taula anterior; _Suport tècnic per hores_ amb unitat **Hora** i política de facturació sobre quantitats demanades.

**Client creat:** Escola Digital BCN (_Vendes → Clients → Nou_, tipus _Companyia_).

**Procés complet:**

1. _Vendes → Pressupostos → Nou_. Client: **Escola Digital BCN**.
2. Línies del pressupost:
    - 1 × Llicència Software Pro → 1.200,00 €
    - 5 h × Suport tècnic per hores (60 €/h) → 300,00 €
3. **Confirmar** el pressupost (passa a comanda de venda).
4. **Crear factura** → _Factura normal_ → **Confirmar** la factura.
5. **Registrar pagament** (diari de banc, import total) → _Crear pagament_.
6. La factura queda en estat **Pagada**.

**Import de la factura:** base imposable 1.500,00 € + IVA 21 % 315,00 € = **1.815,00 €**.

**Lliurable:**

<img src="Pasted%20image%2020261115221555.png" alt="Captura de la factura pagada" width="800">

---

## **3.4 Operacions de compra**

**Producte creat** (_Compres → Productes → Nou_): **Hosting anual premium**, tipus _Servei_, marcat com a _Es pot comprar_, cost 960,00 € **(dada inventada)**. A la pestanya _Compra_, política de control: _Sobre quantitats demanades_ (perquè un servei no es rep físicament).

**Proveïdor creat:** CloudWare (_Compres → Proveïdors → Nou_, tipus _Companyia_).

**Procés complet:**

1. _Compres → Sol·licituds de pressupost → Nou_. Proveïdor: **CloudWare**.
2. Línia: 1 × Hosting anual premium → 960,00 €.
3. **Confirmar la comanda** de compra.
4. **Crear factura** (factura de proveïdor) → **Confirmar**.
5. **Registrar pagament** → _Crear pagament_.
6. La factura del proveïdor queda en estat **Pagada**.

**Import de la factura:** base imposable 960,00 € + IVA 21 % 201,60 € = **1.161,60 €**.

---

## **3.5 Projectes**

1. _Projecte → Nou_. Nom: **Implementació Software per FinanCorp**. Client: **FinanCorp**.
2. Tasques creades dins del projecte i assignades segons el rol:

|Tasca|Assignada a|Motiu|
|---|---|---|
|Anàlisi inicial|**Marc Vidal** (CTO)|Defineix els requisits i l’arquitectura tècnica del projecte, tasca pròpia d’un perfil de direcció tècnica.|
|Desenvolupament del mòdul principal|**Clara Benet** (Desenvolupadora Backend)|El mòdul principal és la part de lògica de programari, pròpia d’un perfil de backend.|

**Lliurable:**

<img src="Pasted%20image%2020261115221946.png" alt="Captura del projecte amb les tasques" width="800">

---

## **3.6 Pregunta final**

**Per què és important configurar correctament els permisos i rols dels usuaris en un ERP?**

Perquè cada treballador només ha de veure i modificar la informació que necessita per fer la seva feina. Això protegeix dades sensibles, com ara preus, costos, factures i dades de clients, i redueix el risc d’errors o canvis accidentals. També permet separar funcions, per exemple que no sigui la mateixa persona qui compra, aprova i paga, cosa que ajuda a prevenir fraus. A més, facilita complir normatives com el RGPD i saber qui ha fet cada acció en cas d’auditoria. Finalment, uns rols ben definits mantenen el sistema ordenat i fàcil d’ampliar quan l’empresa creix.