<<<<<<< HEAD
# Definition of Done – Aligné aux Critères d’Acceptation

Une tâche est considérée comme “Done” uniquement si tous les points applicables ci-dessous sont validés.

---

## 1. Fonctionnalités Métier

### 1.1 Gestion des utilisateurs
- La création de compte respecte :
  - Mot de passe ≥ 8 caractères
  - Email unique (message d’erreur si déjà utilisé)
- Les données utilisateur sont stockées correctement en base.
- La connexion renvoie un JWT valide et stocké en local.
- Le JWT est testé : expiration, rejet des requêtes protégées si invalide.
- La redirection post-connexion fonctionne.

### 1.2 Création de quiz
- Le quiz contient entre **5 et 20 questions**.
- Chaque question est de type **QCM** ou **Vrai/Faux**.
- Les tags peuvent être ajoutés et enregistrés.
- Le backend valide toutes les règles métier.

### 1.3 Import / Export JSON
- L’import accepte uniquement un JSON valide et conforme au modèle.
- Un message d’erreur apparaît si le format est incorrect.
- L’export JSON contient :
  - questions
  - réponses
  - difficulté
  - tags
- L’import/export est testé en unitaire et intégration.

### 1.4 Navigation et déroulement du quiz
- Boutons Suivant / Retour fonctionnels.
- Les réponses restent enregistrées même en revenant.
- La limite de temps par question est respectée (timer fonctionnel).
- Les cas limites sont gérés (déconnexion, rafraîchissement…).

### 1.5 Mode plein écran anti-triche
- Le bouton “Passer en plein écran” est visible dès le début.
- Le passage et la sortie plein écran fonctionnent (ESC + UI).
- L’interface s’adapte en mode plein écran.

### 1.6 Correction et affichage
- Le backend compare automatiquement les réponses.
- Le score final est généré et enregistré en base.
- L’affichage respecte :
  - réponses correctes en vert
  - incorrectes en rouge
  - bonne réponse affichée après validation
- Aucune réponse ne peut être modifiée après soumission.

### 1.7 Tableau de bord statistiques
- Les statistiques affichent :
  - score moyen
  - taux de bonnes réponses
- Les graphiques sont réalisés avec **Chart.js**.
- Les données proviennent de l’API (testé).

### 1.8 Export PDF
- Le PDF est généré côté backend via **ReportLab**.
- Le PDF contient :
  - nom du quiz
  - nom de l’utilisateur
  - date
  - score + détails
- Le fichier PDF s’ouvre correctement après téléchargement.

---

## 2. Qualité du Code
- Code conforme aux normes (PEP8 / ESLint + Prettier).
- Aucun code mort, console.log, print ou commentaire inutile.
- Pas de nouvelle dette technique.
- La pull request a été relue et approuvée par un autre développeur.

---

## 3. Tests

### 3.1 Couverture
- Couverture globale **≥ 40%**.

### 3.2 Tests unitaires
- Règles métier (mot de passe, email…)
- Validation JSON
- Correction des réponses
- Services et utilitaires

### 3.3 Tests d’intégration
- Scénarios complets :
  - Inscription → Connexion → Création de quiz
  - Quiz → Soumission → Score
  - Import → Export JSON
  - Export PDF → Téléchargement

### 3.4 Tests Frontend
- Composants React testés :
  - rendu
  - interactions
  - gestion des états d’erreur

---

## 4. Expérience Utilisateur
- Interface conforme à la maquette / style guide.
- Responsive : mobile, tablette, desktop.
- Feedback utilisateur (erreurs, succès, loaders).
- Accessibilité : labels clairs, navigation clavier.

---

## 5. Sécurité
- Mots de passe hashés.
- Aucune donnée sensible exposée.
- Permissions vérifiées (ex : seuls créateurs peuvent créer un quiz).
- JWT signé, expirant, vérifié à chaque requête.
- Endpoints protégés testés systématiquement.

---

## 6. Déploiement & CI/CD
- Le build frontend/backend se fait sans erreur.
- Le pipeline CI/CD :
  - se déclenche sur la branche **main**
  - déploie automatiquement frontend et backend
- Les URLs de production sont fonctionnelles.
- Les variables d’environnement sont documentées et chargées.

---

## 7. Dockerisation
- Dockerfile backend et frontend fonctionnels.
- docker-compose lance :
  - frontend
  - backend
  - base de données
- Les services communiquent correctement.
- La documentation explique comment lancer les containers.

---

## 8. Documentation
- README à jour.
- Architecture.md à jour.
- API.md / Swagger à jour.
- Les parties complexes du code sont commentées.

---

## 9. Validation Finale
- Tous les critères métier sont respectés.
- Tous les tests passent.
- Documentation complète.
- Déploiement fonctionnel.
- Démonstration manuelle validée.

---
