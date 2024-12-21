# Fonctionnalités SMART

## 1. Unifier plusieurs fichiers CSV dans une base consolidée
**Résumé :** Combine divers fichiers CSV sélectionnés, contenant des informations d’inventaire, en une base de données unique.

**Explication :** Les fichiers fournis par l’utilisateur sont chargés, contrôlés, puis fusionnés dans un seul tableau, permettant une vision centralisée pour l’analyse.

- **Spécifique :** Rassembler plusieurs fichiers CSV relatifs à l’inventaire en une seule base de données.
- **Mesurable :** Chaque fichier est chargé et validé avant d’être intégré.
- **Atteignable :** Réalisé via la méthode `load_csv_files` de la classe `InventoryManager`.
- **Pertinent :** Répond au besoin de regrouper les données pour une gestion simplifiée.
- **Temporellement défini :** La consolidation s’effectue immédiatement lors de l’exécution.

---

## 2. Recherche d'informations facilitée

### Recherche par nom de produit
**Résumé :** Localiser un produit à partir d’un nom complet ou partiel.

**Explication :** Le système parcourt la colonne des noms de produits dans la base consolidée et retourne les résultats correspondants.

- **Spécifique :** Identifier rapidement un ou plusieurs produits à partir de leur désignation.
- **Mesurable :** Affiche une liste des produits trouvés correspondant à la recherche.
- **Atteignable :** Implémenté grâce à la méthode `search_by_name`.
- **Pertinent :** Facilite la localisation des produits dans la base.
- **Temporellement défini :** Les résultats sont affichés instantanément après la requête.

### Recherche par catégorie
**Résumé :** Repérer les produits appartenant à une catégorie spécifique.

**Explication :** Le programme filtre les données en fonction de la catégorie choisie et affiche les produits correspondants.

- **Spécifique :** Permet de rechercher des articles par catégorie définie.
- **Mesurable :** Affiche une liste regroupant les articles de cette catégorie.
- **Atteignable :** Réalisé à l’aide de la méthode `search_by_category`.
- **Pertinent :** Utile pour analyser un groupe de produits homogènes.
- **Temporellement défini :** Résultats fournis immédiatement après la saisie.

### Recherche par plage de prix
**Résumé :** Identifier les produits dont les prix se situent dans une fourchette donnée.

**Explication :** Le système filtre les produits dont le prix est compris entre une limite basse et haute précisée par l’utilisateur.

- **Spécifique :** Localiser des produits selon une plage tarifaire.
- **Mesurable :** Affiche une liste de résultats correspondant aux critères.
- **Atteignable :** Géré via la méthode `search_by_price_range`.
- **Pertinent :** Permet d’évaluer les produits en fonction de leur coût.
- **Temporellement défini :** Recherche exécutée instantanément après l’entrée des paramètres.

---

## 3. Afficher les données consolidées
**Résumé :** Présenter l’ensemble des informations d’inventaire sous forme de tableau clair.

**Explication :** Toutes les données issues des fichiers CSV fusionnés sont présentées pour offrir une vue d’ensemble du stock.

- **Spécifique :** Proposer une visualisation organisée de l’ensemble des données consolidées.
- **Mesurable :** Montre tous les produits inclus dans la base.
- **Atteignable :** Accessible via une option dédiée dans le menu.
- **Pertinent :** Permet de vérifier le contenu et l’intégrité des données consolidées.
- **Temporellement défini :** L’affichage est instantané à la demande.

---

## 4. Générer un rapport exportable
**Résumé :** Produire un fichier CSV contenant un récapitulatif des données d’inventaire, avec des statistiques globales et par catégorie.

**Explication :** Le système calcule et compile des informations telles que le nombre total de produits, les quantités disponibles, et la valeur globale. Les données sont exportées dans un fichier CSV.

- **Spécifique :** Création d’un rapport comprenant : 
  - Le total des produits.
  - La quantité globale en stock.
  - La valeur cumulée des stocks.
  - Des statistiques regroupées par catégorie.
- **Mesurable :** Le fichier généré contient toutes les informations calculées.
- **Atteignable :** Implémenté via la méthode `generate_report`.
- **Pertinent :** Essentiel pour l’analyse des données consolidées et leur partage.
- **Temporellement défini :** Le rapport est généré immédiatement après sollicitation.

---

## 5. Gestion intuitive des erreurs
**Résumé :** Garantir une utilisation fluide et robuste en signalant les erreurs rencontrées, comme des fichiers manquants ou des données incorrectes.

**Explication :** Le programme détecte et notifie les erreurs courantes à l’utilisateur via des messages clairs.

- **Spécifique :** Identifier et signaler des problèmes comme les fichiers absents ou les formats non valides.
- **Mesurable :** Affiche des notifications spécifiques pour chaque erreur.
- **Atteignable :** Géré à l’aide de blocs `try/except` et de levées d’exceptions (`raise`).
- **Pertinent :** Améliore l’expérience utilisateur et la fiabilité du programme.
- **Temporellement défini :** Les erreurs sont signalées dès qu’elles surviennent.

## Utilisation des outils dans le projet

Pour ce projet, j’ai utilisé **ChatGPT (version 4)** et **Claude (version 3.5)**. Voici un résumé de leur contribution :

### ChatGPT
ChatGPT a été essentiel pour :
- Structurer le projet.
- Définir les fonctionnalités.
- Concevoir l’architecture.
- Résoudre des problèmes techniques précis.

#### Exemples d’utilisations :
- Compréhension et mise en œuvre de tests unitaires avec `unittest`.

Cependant ChatGPT a parfois proposé des solutions disproportionnées ou inutilement longues, comme une implémentation de plus de 100 lignes pour manipuler des données CSV, alors qu'une version plus concise de 20 lignes était suffisante.
---

### Claude
Claude s’est démarqué par sa capacité à :
- Rédiger des tests unitaires fiables, fonctionnant sans nécessiter de corrections.

En comparaison, il s’est montré plus efficace que ChatGPT sur cet aspect.

---

### Conclusion
Ces outils ont permis de :
- Gagner du temps.
- Améliorer certaines parties du projet.

Cependant ils ont aussi leurs **limites**. Une combinaison avec des recherches manuelles reste indispensable pour obtenir un résultat optimal.