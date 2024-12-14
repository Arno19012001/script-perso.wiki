# Acquis d'apprentissage visé : CDC.1-besoins

**Cahier des charges : Système d’automatisation de gestion d’inventaire**

---

### **1. Contexte et objectifs**

L’entreprise souhaite automatiser la gestion de ses stocks afin d’améliorer l’efficacité et la précision de ses opérations. Actuellement, les données relatives aux stocks sont fournies sous forme de fichiers CSV à raison d’un fichier par département ou par catégorie de produit.

Le projet vise à développer une solution en ligne de commande qui permette de :
- Consolider les fichiers en une base unique.
- Faciliter la recherche d’informations précises sur les produits.
- Générer des rapports récapitulatifs exportables pour un suivi optimal.

L’objectif final est de simplifier la gestion de l’inventaire et d’optimiser les processus de prise de décision.

---

### **2. Fonctionnalités attendues**

#### **2.1. Consolidation des fichiers CSV**

La solution devra permettre :
1. **Chargement automatique des fichiers CSV** :
   - Identification et lecture des fichiers CSV présents dans un répertoire défini.
   - Support des formats de fichiers standard (UTF-8) avec des options pour traiter des fichiers avec ou sans en-têtes.
2. **Fusion des données** :
   - Intégration des données de plusieurs fichiers en une base unique (ex. table ou liste structurée).
   - Élimination automatique des doublons basés sur un identifiant produit unique.
3. **Validation des données** :
   - Vérification des champs obligatoires (nom, quantité, prix unitaire, catégorie).
   - Rapport des erreurs ou incohérences (ex. données manquantes, formats incorrects).

#### **2.2. Recherche et filtrage des informations**

L’outil devra proposer des fonctionnalités interactives pour rechercher et filtrer les données :
1. **Recherche par nom de produit** :
   - Permettre de retrouver un produit en saisissant tout ou partie de son nom.
2. **Filtres par critères multiples** :
   - Afficher les produits selon leur catégorie.
   - Filtrer par plage de prix (ex. produits coûtant entre 10 et 50 €).
   - Identifier les produits en faible quantité (en dessous d’un seuil configurable).
3. **Affichage des résultats** :
   - Présentation tabulaire des résultats, incluant les colonnes principales (nom, quantité, prix, catégorie, valeur totale).

#### **2.3. Génération de rapports dynamiques**

L’application devra produire des rapports exploitables pour une prise de décision efficace :
1. **Rapports par catégorie** :
   - Quantité totale et valeur totale par catégorie de produit.
   - Répartition des produits (nombre de références par catégorie).
2. **Rapport global des stocks** :
   - Estimation de la valeur totale des stocks.
   - Liste des produits en rupture de stock ou proches de la rupture.
3. **Exportation des données** :
   - Génération de fichiers CSV ou texte contenant les rapports.

#### **2.4. Interface utilisateur intuitive en ligne de commande**

L’interface devra offrir une expérience utilisateur fluide :
1. **Menu principal interactif** :
   - Permettre d’accéder facilement aux différentes fonctionnalités (consolidation, recherche, rapport).
2. **Navigation intuitive** :
   - Utilisation de menus à choix multiples et d’invites claires pour guider l’utilisateur.
3. **Gestion des erreurs et messages explicites** :
   - Signaler toute erreur (ex. fichier introuvable, critères invalides).
   - Proposer des solutions pour résoudre les problèmes détectés (ex. fichier manquant).

#### **2.5. Fonctionnalités supplémentaires pour l’extensibilité**

Le système devra être conçu pour permettre des ajouts futurs, tels que :
- **Base de données persistante** : remplacement ou complément du stockage CSV.
- **Métriques supplémentaires** : intégration de nouveaux indicateurs comme les marges bénéficiaires ou les taux de rotation des stocks.
- **Support multilingue** : affichage des messages et rapports dans plusieurs langues.

#### **2.6. Gestion avancée des données**

Pour garantir une gestion robuste et flexible, l’outil devra inclure :
- **Personnalisation des champs à traiter** : permettre de définir dynamiquement les colonnes à inclure dans la consolidation et les rapports.
- **Historisation des modifications** : journalisation des opérations effectuées (ex. fichiers consolidés, recherches exécutées).
- **Planification des tâches** : option pour automatiser certaines opérations (ex. consolidation quotidienne).

---

### **3. Contraintes techniques**

1. **Langage de programmation** : Python, pour ses capacités robustes en manipulation de données.
2. **Dépendances** :
   - Modules standards : `os`, `csv`, `argparse`.
   - Modules tiers : `pandas` pour simplifier les opérations de manipulation et analyse de données.
3. **Compatibilité** :
   - L’outil devra fonctionner sur les principaux systèmes d’exploitation (Windows, macOS, Linux).

---

### **4. Livrables**

1. **Code source** :
   - Bien documenté avec des commentaires explicatifs.
   - Fichier `README` détaillant les étapes d’installation et d’utilisation.
2. **Exemples de fichiers** :
   - Fichiers CSV et rapports générés pour tester le fonctionnement.
3. **Documentation utilisateur** :
   - Guide pas à pas pour exploiter toutes les fonctionnalités de l’outil.

---

### **5. Planning prévisionnel**

1. **Phase 1 : Analyse et préparation**
   - Identification des besoins et collecte des fichiers CSV (1 semaine).
2. **Phase 2 : Développement**
   - Mise en œuvre des fonctionnalités principales (4 semaines).
3. **Phase 3 : Tests et validation**
   - Vérification fonctionnelle et corrections (1 semaine).
4. **Phase 4 : Livraison**
   - Remise du projet final avec documentation (1 semaine).

---

### **6. Critères de succès**

- Toutes les fonctionnalités demandées (consolidation, recherche, génération de rapports) doivent être opérationnelles.
- Interface utilisateur fluide, avec des interactions claires et intuitives.
- Rapports précis, exploitables, et générés dans les formats requis (CSV ou texte).
- Code documenté et extensible pour des améliorations futures.

