# Activitat 1.3 — Sistema operatiu i SGBD adequats per a un ERP-CRM

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA1: Identifica sistemes de planificació de recursos empresarials i de gestió de relacions amb clients (ERP-CRM) reconeixent-ne les característiques i verificant la configuració del sistema informàtic. 

## RECURSOS

 - Teoria RA1

## CONDICIONS DE TREBALL

 - Treball individual
 - Entregar al Moodle l'enllaç del github
 - Github:
   - Continuar amb el repositori de l'activitat **Aav1.2**.
   - Treballar a la branca **ra1**.
   - Al acabar l'activitat, fusionar la branca **ra1** a la branca **main** del github.    

## AVALUACIÓ

 - Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
 - Condicions per a **Apte**:
   - 100% de l'activitat demanada.
   - Entregar l'activitat a la data indicada.
   - Treballar amb branca i l'ús de commits.
 - Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

1. Per als següents sistemes ERP-CRM, ompliu una taula amb el **sistema operatiu compatible** i el **SGBD compatible** de cadascun (busqueu la informació a la documentació oficial de cada fabricant):

   * SAP S/4HANA (o SAP Business One)
   * Microsoft Dynamics 365
   * Odoo
   * SuiteCRM

| Sistema                | Sistema operatiu compatible                                                                                        | SGBD compatible                      |
| :--------------------- | :----------------------------------------------------------------------------------------------------------------- | :----------------------------------- |
| SAP ...                | Nomes es compatible amb linux                                                                                      | nomes es compatible amb SAP HANA     |
| Microsoft Dynamics 365 | al nuvol amb ordinados windous linus i macOS i per a servidors propis  es requreix windous server 2025,2022 o 2019 | Es compatible amb Azule SQL Datavase |
| Odoo                   | Es compatible am linux windous i macOS                                                                             | l'unic SGBD suportat es PostgreSQL   |
| SuiteCRM               | Es compatible am linux windous i macOS                                                                             | suporta MySQL i MariaDB              |

---

2. Si **TechNova S.L.** (vegeu activitat 1) decidís instal·lar un ERP-CRM **on-premise** als seus propis servidors, tenint en compte que l'equip de Desenvolupament ja té coneixements de Linux, quina combinació de **sistema + sistema operatiu + SGBD** recomanaríeu? Justifiqueu-ho.

**Resposta:**

Recomanaria instal·lar Odoo sobre un servidor Linux amb PostgreSQL.

**Justificació:**
Aquesta combinació és adequada perquè l'equip de Desenvolupament ja té coneixements de Linux i, per tant, li seria més fàcil administrar el servidor. Odoo permet integrar diferents departaments, com Vendes, Administració, RRHH, Màrqueting i Desenvolupament, mitjançant els seus mòduls.

A més, PostgreSQL és el sistema gestor de bases de dades utilitzat per Odoo. Utilitzar els programes oficialment compatibles facilita la instal·lació, el manteniment i la resolució de problemes.

També es podria valorar la versió Community d'Odoo per reduir el cost de les llicències, tot i que caldria tenir en compte les despeses d'instal·lació, manteniment i adaptació. D'aquesta manera, TechNova podria tenir més control sobre les seves dades i evitar dependre completament d'un servei al núvol.

---

3. Expliqueu, en 4-5 línies, què podria passar (a nivell tècnic i de suport) si s'intenta instal·lar un ERP-CRM amb un SGBD que **no** és oficialment compatible segons el fabricant.

**Resposta:**
el programa podria no funcionar correctament o ni tan sols completar la instal·lació. També podrien aparèixer errors en les consultes, pèrdues d'informació o problemes de rendiment. A més, el fabricant podria no oferir suport tècnic per a aquesta configuració.