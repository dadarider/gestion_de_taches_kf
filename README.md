#  API de Gestion de Tâches - ToDo List

Bienvenue sur le projet **ToDo List**, une API RESTful développée avec Spring Boot pour gérer vos tâches quotidiennes.

---

##  Fonctionnalités principales

- **Créer une tâche**
- **Lire toutes les tâches** (filtrage possible par statut)
- **Modifier une tâche**
- **Supprimer une tâche**

---

##  Prérequis

- **IDE recommandé** : IntelliJ IDEA (ou VS Code)
- **Outils de test** : Swagger UI, Postman
- **Environnement** : JDK 21, Maven

---

##  Configuration de la base de données

1. Créez une base PostgreSQL nommée `todolist` via pgAdmin ou en ligne de commande :
   ```bash
   createdb todolist
   ```
2. Si vous utilisez un autre nom, modifiez les informations de connexion dans `application.properties` ou `application.yml`.

---

##  Importation et lancement du projet

1. **Ouvrir le dossier du projet** dans votre IDE.
2. Laissez l’IDE configurer les dépendances Maven automatiquement.
3. Compilez le projet.
4. Lancez l’application via la classe principale annotée `@SpringBootApplication` (bouton "run" de l’IDE).

---

##  Tester l’API avec Swagger

1. Démarrez l’application.
2. Accédez à l’interface Swagger :
   - [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
   - ou [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

---

##  Exemples d’utilisation

### ➕ Ajouter une tâche (POST)

- Dans Swagger UI, ouvrez le contrôleur POST `/taches`.
- Cliquez sur "Try it out" et utilisez ce JSON :
  ```json
  {
    "titre": "Faire les courses",
    "description": "Acheter du lait et des œufs",
    "statut": "EN_COURS"
  }
  ```
- Cliquez sur "Execute" et vérifiez la réponse.

###  Mettre à jour une tâche (PUT)

- Ouvrez le contrôleur PUT `/taches/{id}`.
- Cliquez sur "Try it out" et modifiez le JSON :
  ```json
  {
    "titre": "Faire les courses",
    "description": "Acheter du lait et des œufs",
    "statut": "EN_COURS"
  }
  ```
- Cliquez sur "Execute" et vérifiez la réponse.

---

##  Supprimer une tâche (DELETE)

- Utilisez le contrôleur DELETE `/taches/{id}` dans Swagger UI.

---

##  Contact

Pour toute question ou suggestion, n’hésitez pas à ouvrir une issue ou à me contacter ! 691966716

---