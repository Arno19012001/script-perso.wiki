# Acquis d'apprentissage visé : PY1.4-IDE

J'ai installé et utilisé linter flake8 il  m'a permis d'améliorer mon code et de minimiser les erreurs présentes dedans.

## Première utilisation : 

![Capture d'écran 2024-12-15 153215](https://github.com/user-attachments/assets/c91385ca-8938-488c-be21-9539c266544a)

## Deuxième utilisation : 

![Capture d'écran 2024-12-15 153653](https://github.com/user-attachments/assets/14d7d788-2388-4f51-acd5-e989139a1449)

On peut voir que le nombre d'erreurs a nettement diminué.

### Qu'est-ce qu'un IDE ?

Un **IDE (Integrated Development Environment)** est un logiciel qui fournit un environnement complet pour écrire, tester et déboguer du code. Un IDE regroupe plusieurs outils nécessaires pour le développement dans une interface unique.

#### Caractéristiques principales d’un IDE :
1. **Éditeur de code avancé** : Auto-complétion, coloration syntaxique, pliage de code.
2. **Débogueur** : Permet d'exécuter le code pas à pas et d'analyser les erreurs.
3. **Gestion de projets** : Organisation des fichiers et des dossiers.
4. **Intégration avec des outils externes** : Contrôle de version (ex : Git), tests unitaires, gestion des dépendances.
5. **Exécution et visualisation** : Permet d’exécuter le code directement depuis l’interface.

#### Exemple avec **PyCharm** :
- **Éditeur intelligent** : PyCharm propose des suggestions pour compléter du code Python.
- **Débogage intégré** : On peut placer des points d'arrêt et analyser chaque étape de l'exécution.
- **Outils intégrés** : PyCharm intègre des outils comme Git, des systèmes de gestion de bases de données, et un terminal.

---

### Qu'est-ce qu'un linter ?

Un **linter** est un outil qui analyse le code source pour détecter les erreurs, mauvaises pratiques, ou non-conformités aux standards de codage. Le but est d'améliorer la qualité du code.

#### Que fait un linter ?
1. **Détection d’erreurs syntaxiques** : Oublis de parenthèses, virgules mal placées, etc.
2. **Détection de mauvaises pratiques** : Variables inutilisées, importations redondantes.
3. **Conformité aux standards** : Vérifie que le code suit des conventions comme PEP 8 pour Python.
4. **Réduction des bugs potentiels** : En identifiant des zones du code susceptibles de poser problème.

#### Exemple avec **PyCharm** :
- PyCharm intègre des **linters** comme **Pylint**, **Flake8**, et **Black** pour Python.
- Dès que vous écrivez du code, PyCharm peut signaler les erreurs directement dans l'éditeur avec des soulignements et des messages d’avertissement.
- Exemple : Si vous nommez une variable `my_var` alors que votre projet impose une convention camelCase, le linter vous en informera.

---

### Linter intégré à PyCharm

PyCharm dispose d’un **linter intégré**, qui peut être configuré selon nos besoins :
1. **Inspection du code en temps réel** : Dès qu'on écrit, PyCharm signale les erreurs syntaxiques, les mauvaises pratiques et les violations des conventions.
2. **Personnalisation** : On peut activer/désactiver certaines inspections, ou utiliser un linter externe comme **Pylint** ou **Flake8** en l'intégrant à PyCharm.
3. **Support de standards** : Par défaut, PyCharm suit les conventions Python (comme PEP 8), mais on peut configurer des règles spécifiques à notre projet.

---

### Résumé
1. **IDE (PyCharm)** : Outil complet pour écrire, exécuter, et gérer du code. PyCharm facilite la productivité grâce à ses nombreuses fonctionnalités.
2. **Linter** : Outil pour analyser et améliorer le code. PyCharm intègre un linter et peut en utiliser des externes comme Pylint ou Flake8.


