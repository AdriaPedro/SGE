## RESOLUCIÓ
### 1. Informe d'operacions realitzades
* 1
	* **Operació:** Revisar el sistema operatiu i la versió de l'ordinador.
	* **Comanda/acció executada:** ``Get-ComputerInfo | Select-Object OsName, OsVersion, OsBuildNumber``
	* **Resultat obtingut:** 
		* OsName Windows 11 Home 
		* OsVersion 10.0.26300 
		* OsBuildNumberMicrosoft  26300
	* **Data:** 13/10/2026
* 2
	* **Operació:** Revisar el sistema operatiu i la versió de l'ordinador.
	* **Comanda/acció executada:** ``python --version``
	* **Resultat obtingut:** Python 3.15.0
	* **Data:** 13/10/2026
* 3
	* **Operació:** Revisar el sistema operatiu i la versió de l'ordinador.
	* **Comanda/acció executada:** ``psql --version``
	* **Resultat obtingut:** command not found
	* **Data:** 13/10/2026
* 4
	* **Operació:** Revisar el sistema operatiu i la versió de l'ordinador.
	* **Comanda/acció executada:** ``Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{n="Usat(GB)";e={[math]::Round($_.Used/1GB,1)}}, @{n="Lliure(GB)";e={[math]::Round($_.Free/1GB,1)}}``
	* **Resultat obtingut:** 
		* C: Name Usat(GB)166,8      Lliure(GB)757,7
		* G: Name Usat(GB)13,2        Lliure(GB)1,8
	* **Data:** 13/10/2026
* 5
	* **Operació:** Revisar el sistema operatiu i la versió de l'ordinador.
	* **Comanda/acció executada:** ``netstat -ano | findstr :5432``
	* **Resultat obtingut:** 
		````
		  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       7360
		  TCP    [::]:5432              [::]:0                 LISTENING       7360
		````
	* **Data:** 13/10/2026
* 6
	* **Operació:** Revisar el sistema operatiu i la versió de l'ordinador.
	* **Comanda/acció executada:** ``netstat -ano | findstr :8069``
	* **Resultat obtingut:** 
	* **Data:** 13/10/2026
### 2. Documentació d'una incidència
- 
	* **Data i hora:** 13/10/26 12:30
	* **Descripció del problema:** No està instal·lat psql
	* **Passos per reproduir-lo:**
		* 1 no tenir instal·lat psql a la màquina
		* 2 utilitzar psql --version
	* **Missatge d'error obtingut:** command not found
	* **Causa detectada:** no tenir instal·lat psql
	* **Solució aplicada (o proposada):** instal·la psql mitjançant winget al terminal
* 
	* **Data i hora:** 13/10/26 12:55
		* **Descripció del problema:** Port ocupat
		* **Passos per reproduir-lo:**
			* 1 tenir el port ocupat
			* 2 utilitzar netstat -ano | findstr :
		* **Missatge d'error obtingut:** 
		```
		  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       7360
		  TCP    [::]:5432              [::]:0                 LISTENING       7360
		```
		* **Causa detectada:** que el port utilitzat estigui ocupat per un altre procés
		* **Solució aplicada (o proposada):** Configurar el port perquè l'utilitzi el que necessitem

Canvis respecte a l'original:
- Ortografia: «RESOLUCIÓ», «versió», «de l'ordinador», «està», «instal·lat/instal·la», «màquina», «tenir», «mitjançant», «procés», «perquè» i «necessitem».
- Format: he tancat els accents greus de la comanda de l'operació 5 (``netstat -ano | findstr :5432``), que et trencaven el markdown.

A la meva resposta anterior vaig deixar sense la línia «Missatge d'error obtingut» de la segona incidència; aquí ja hi és, amb el seu contingut original.