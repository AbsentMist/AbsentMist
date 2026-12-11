# Bonjour, je suis Jean-Daniel Guillermet 👋

Diplômé d'un **Bachelor en informatique de gestion (HEG Genève)**, entre métier et technique : analyse des besoins, gestion de projet, développement web et intelligence artificielle.

📍 Genève · 📧 [jdguiller@gmail.com](mailto:jdguiller@gmail.com)

---

## 🚀 Projets

### 🏃 Inscription Running — Plateforme d'inscription à des courses à pied
*Projet de développement sur mandat · équipe de 4 · sept. 2025 – mai 2026*

Refonte complète, à partir de zéro, de la plateforme d'inscription d'une association genevoise qui organise des courses à pied. L'ancien site était peu intuitif et obligeait les organisateurs à faire beaucoup de tâches à la main. Nous avons travaillé directement avec la mandante, en lui présentant une démo à chaque fin de sprint.

**Ce que fait l'application**
- Parcours d'inscription simplifié : options (repas, navettes), codes promo, groupes, transfert de dossard
- Espace participant : inscriptions, profil, équipes, coureurs rattachés (enfants)
- Tableau de bord organisateur : gestion des courses et des options, tri et filtres, export Excel/CSV, e-mails automatiques
- Paiement : Payrexx (TWINT, PostFinance) retenu après une analyse comparative, mais pas intégré, car l'association n'a pas souhaité communiquer ses données bancaires

**Points techniques**
- **594 tests automatisés** (PHPUnit côté backend, Vitest côté frontend)
- API Laravel sécurisée : Sanctum, protection CSRF, ORM Eloquent
- Base MariaDB hébergée sur **AWS RDS**, application conteneurisée avec **Docker**
- CI/CD : chaque fusion sur `main` redéploie automatiquement l'environnement de test
- GitHub Flow (branches + Pull Requests) · Scrum · maquettes sur Figma

**Mon rôle**
- **Développeur full-stack** : fonctionnalités frontend et backend réparties à chaque sprint, sur l'ensemble de l'application
- **Déploiement et processus de développement** : conception de la stratégie de déploiement (Docker, Render, AWS RDS), du workflow GitHub Flow et de la stratégie de tests
- **Gestion des risques** : suivi du registre des risques et alertes à l'équipe
- **Rédaction des procès-verbaux** des réunions avec la mandante et le comité de pilotage

`Laravel 12` `PHP 8.2` `Vue.js 3` `Pinia` `Tailwind CSS` `MariaDB` `AWS RDS` `Docker` `PHPUnit` `Vitest`

💻 [Code source](https://github.com/AbsentMist/plateforme-inscription-courses)

---

### 🌱 Impact écologique de l'IA générative — Étude stratégique
*Mandat de recherche pour une entreprise industrielle genevoise · équipe de 5 · sept. – déc. 2025*

Comment une grande entreprise peut-elle **mesurer et réduire la consommation énergétique** de ses outils d'IA générative sans perdre en efficacité ? Nous avons comparé une dizaine de modèles (GPT, Claude, Gemini, Llama, Mistral) et présenté nos résultats au siège.

**Démarche**
- Comparaison de l'énergie et du CO₂ par requête sur trois types de prompts (court, moyen, long), à partir de benchmarks scientifiques
- Comparaison LLM / moteur de recherche classique, et cloud / on-premise
- Analyse coût/valeur : quel modèle pour quel usage (traduction, extraction, idéation, génération de code)

**Recommandations clés**
- Utiliser par défaut les modèles légers (« mini ») et réserver les modèles de raisonnement aux tâches qui en ont vraiment besoin
- Afficher un avertissement énergétique dans les outils internes
- Former les équipes à écrire de meilleurs prompts, plus courts
- Suivre la consommation de tokens dans un tableau de bord

**Mon rôle**
- **Responsable communication** : interlocuteur principal du mandant (réunions, validation des hypothèses, clarification des attentes), de l'enseignant et du groupe partenaire
- **Analyse des coûts** : comptage des tokens par modèle (tokenizers Claude, Gemini, Mistral, Llama) et calcul du coût par requête à partir des grilles tarifaires des API

📄 [Synthèse du rapport](synthese-etude-ia.md)

---

### 🥽 Lasagne42 — Jeu vidéo en réalité virtuelle
*Projet indépendant · équipe de 3 · 2025 – 2026*

Jeu de cuisine en réalité virtuelle où le joueur doit préparer le plus de lasagnes possible en un temps limité, **sans manette**. Les mains du joueur deviennent ses outils grâce à la **reconnaissance de gestes** :
- ✋ main plate tendue → **couteau**
- ✌️ geste des ciseaux → **ciseaux** qui coupent
- 🤜🤛 deux poings à l'horizontale → **rouleau** pour étaler la pâte
- 🖐️ paume posée sur une canette → **ouverture** de la canette

**Mon rôle**
- **Conception du jeu** en équipe : gameplay et fonctionnalités
- **Développement de toute la partie animation des aliments** en C# sous Unity

`Unity` `C#` `Réalité virtuelle` `Git`

[![Vidéo de gameplay Lasagne42](https://img.youtube.com/vi/5meIV0sJ6FI/0.jpg)](https://youtu.be/5meIV0sJ6FI)

🎥 [Vidéo de gameplay](https://youtu.be/5meIV0sJ6FI) · 💻 [Code source (GitLab)](https://gitlab.com/lasagne42/Lasagne42)

---

## 🛠️ Compétences

| Domaine | Technologies |
|---|---|
| Langages | Python, Java, PHP, JavaScript, C#, SQL |
| Web | Django, Laravel, Vue.js, HTML/CSS, Tailwind |
| Bases de données | MariaDB, PostgreSQL |
| Cloud & DevOps | AWS (RDS), Docker, Git, CI/CD |
| IA | Développement assisté par IA (Claude Code), IA générative |
| Méthodes & outils | Scrum, GitHub Flow, Figma, tests automatisés |
