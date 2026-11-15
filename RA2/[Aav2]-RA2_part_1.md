# **Activitat 2.1 Creació i Gestió d’una Empresa**

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## RECURSOS

 - Teoria RA2

## CONDICIONS DE TREBALL

 - Treball individual.
 - Entregar al Moodle l'enllaç del github.
 - Github:
   - Treballar en el mateix repositori de la **RA1**.
   - Crear una branca (al terminal) de nom **ra2** (**git branch ra2**) i ubicar-se a la branca (**git checkout ra2**).
   - En acabar l'activitat, fusionar la branca **ra2** a la branca **main** del github.    

## AVALUACIÓ

 - Activitat avaluable amb nota de 0 a 100.
 - Entregar l'activitat a la data indicada.
 - Treballar a la branca **ra2**.
 - Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

Crear una empresa fictícia que us agradi i recrear els seus processos i funcionament. 

# **Part 1 - Creació i planificació:**

### **Definició de l’empresa**

- Nom, missió i visió.
    - **Nom:** Esplai Bon-Vent
    - **Missió:** Educar els infants i joves en el lleure, a través d’activitats setmanals i colònies, perquè esdevinguin persones crítiques i compromeses amb la construcció d’una societat més justa i igualitària.
    - **Visió:** Ser una entitat d’educació en el lleure de referència al nostre entorn, que creixi any rere any en nombre d’infants i joves participants, mantenint la qualitat educativa i els valors que ens defineixen.
- Sector d’activitat i productes/serveis.
    - **Sector:** Educació en el lleure.
    - **Serveis:**
        - Activitat cada cap de setmana durant tot el curs.
        - Colònies de 2 dies a finals de febrer.
        - Colònies de 8 dies a l’estiu.
- Organigrama bàsic de rols, exemple:
    - Model horitzontal, sense jerarquies. Un equip de coordinació, amb una persona responsable de cada àrea, pren les decisions de manera col·lectiva.

```
	        Equip de coordinació (sense jerarquia)
	   ┌───────────┬───────────┬───────────┬───────────────────┐
	Secretaria   Economia   Comunicació   Material i neteja
```

- Model de negoci (B2B, B2C, etc.).
    - B2C. Les famílies paguen una quota per cada activitat en què participen els seus fills i filles (activitats de cap de setmana, colònies de 2 dies i colònies de 8 dies). Hi ha un sistema de beques perquè cap infant quedi exclòs per motius econòmics.
- Forma jurídica (SL, SA, etc).
    - Associació sense ànim de lucre. Els excedents econòmics es reinverteixen íntegrament en les activitats i en el sistema de beques.
- Pressupost que teniu disponible.
    - 5.000 € anuals. No hi ha despesa de lloguer perquè l’entitat disposa d’un local cedit gratuïtament, de manera que el pressupost es destina a les activitats, el material i les beques.

### **Planificació del flux de processos**

- Clients i proveïdors ficticis.
    - **Clients:** famílies dels infants i joves participants.
    - **Proveïdors:**
        - Casa de colònies (canvia cada any).
        - Makro (aliments i begudes).
        - Hiper Montigalà (utensilis i material).
- Departaments.
    - Secretaria
    - Economia
    - Comunicació
    - Material i neteja
- Productes/serveis.
    - Activitat de cap de setmana (un dia, cada cap de setmana del curs).
    - Colònies de 2 dies (finals de febrer).
    - Colònies de 8 dies (estiu).
- Treballadors.
    - 12 monitors i monitores (voluntaris), 3 per comissió. La primera persona de cada comissió és la responsable dins de l’equip de coordinació. Els noms són ficticis.
        - **Secretaria:** Laia Ferrer (responsable), Pau Soler, Marta Vidal.
        - **Economia:** Jordi Puig (responsable), Núria Camps, Arnau Roca.
        - **Comunicació:** Carla Mas (responsable), Oriol Serra, Aina Bosch.
        - **Material i neteja:** Marc Vila (responsable), Clara Pons, Biel Costa.
- Processos (fabricació, si escau, recursos humans, informes).
    - **Fabricació:** no escau.
    - **Inscripció:** les famílies omplen un formulari d’inscripció (Secretaria).
    - **Cobrament:** transferència bancària (enviant el comprovant), targeta o efectiu a l’esplai (Economia).
    - **Compres:** aliments al Makro i utensilis a Hiper Montigalà (Material i neteja i Economia).
    - **Contractació de la casa de colònies** (Economia i coordinació).
    - **Comunicació amb les famílies** (Comunicació).
    - **Recursos humans:** gestió dels 12 monitors i de les seves comissions.
    - **Informes:** balanç econòmic i llistat de participants per activitat.
    - **Beques:**
        1. La família s’inscriu amb el formulari d’inscripció (Secretaria).
        2. Presenta la documentació que demana la Generalitat (Secretaria la recull i la tramita).
        3. La Generalitat resol la sol·licitud.
        4. L’esplai comunica el veredicte a la família (Secretaria).
        5. La família paga l’import restant que no cobreix la beca (Economia ho registra).
- Explicació d’un flux complet:
    - Comanda de client → compra a proveïdor → entrega → factura. En el cas de les colònies de 8 dies:
        1. La família omple el formulari d’inscripció → Secretaria registra el participant.
        2. Si sol·licita beca, se segueix el procés de beques (la Generalitat resol i la família paga la part restant).
        3. La família paga la quota (transferència amb comprovant, targeta o efectiu) → Economia comprova el pagament i el registra.
        4. Economia contracta la casa de colònies (proveïdor).
        5. Material i neteja compra aliments al Makro i utensilis a Hiper Montigalà.
        6. Es realitzen les colònies amb els monitors.
        7. Economia emet la factura/rebut a la família i tanca el cobrament.
	<a href="SGE/RA2/imag/diagrama_flux.drawio.png">Diagrama del flux de l'esplai Bon-Vent</a>


# **Part 2 - Implantació:**

* Crear la BD  
* Activar els mòduls corresponents  
	* <a href="SGE/RA2/imag/Pasted image 20261115191848.png">Captura: mòduls activats</a>
* Crear els proveïdors  
	* <a href="SGE/RA2/imag/Pasted%20image%2020261115192305.png">Captura: proveïdors</a>
* Crear els productes o serveis  
	* Seria crear un punt on els families omplisin el furmulari per inscriure el seu infant
* Crear els clients  
	* <a href="SGE/RA2/imag/Pasted%20image%2020261115194131.png">Captura: clients</a>
* Crear usuaris / empleats
	* <a href="SGE/RA2/imag/Pasted%20image%2020261115193552.png">Captura: usuaris i empleats</a>

# **Part 3 - Gestió:**

Guia explicativa acompanyada de captures de pantalla del flux de la vostra empresa des del moment d’una compra o contractació d’un servei fins al cobrament. Simple però entenedora.

Pròleg: La guia ve sense fotos perquè no he sabut fer un formulari en línia dins d’Odoo.

1- La família entraria al formulari mitjançant un enllaç que es proporcionaria a través de l’esplai.
2- La família ompliria les dades i enviaria el formulari.
3- Un empleat revisaria que les dades fossin correctes i, si la família ja s’havia apuntat, només actualitzaria els canvis a la base de dades.
4- Si tot és correcte, s’enviarà un correu confirmant la inscripció i explicant les formes de pagament.
5- Una vegada ja estigui pagat, s’actualitza la base de dades i el nen ve de colònies.