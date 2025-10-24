# Projet TP Hibernate - Gestion de Salles et Machines

## 1. Résultat de l'exécution du programme
![Résultat de l'exécution](images/img.png)  
*Capture de la fenêtre après exécution de la classe `Test`.*

---

## 2. Table `Machine`
![Table Machine](images/img_1.png)  
*Capture de la table `Machine` dans la base de données MySQL.*

---

## 3. Table `Salle`
![Table Salle](images/img_2.png)  
*Capture de la table `Salle` dans la base de données MySQL.*

---

## 4. Test `MachineServiceTest`
![Test MachineServiceTest](images/img_3.png)  
*Capture de l'exécution des tests unitaires pour le service `MachineService`.*

---

## 5. Test `SalleServiceTest`
![Test SalleServiceTest](images/img_4.png)  
*Capture de l'exécution des tests unitaires pour le service `SalleService`.*

---

## Notes
- Hibernate est configuré pour générer automatiquement les tables si elles n'existent pas (`hbm2ddl.auto=update`).
- Base de données utilisée : MySQL
- Entités : `Machine` et `Salle`
- Services CRUD : `MachineService` et `SalleService`
- Tests unitaires vérifient la création, suppression et mise à jour des entités.
