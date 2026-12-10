# 🌱 Impact écologique de l'IA générative en entreprise — Synthèse

*Mandat de recherche pour une entreprise industrielle genevoise · HEG Genève · équipe de 5 · sept. – déc. 2025*
*Résultats présentés au siège du mandant en décembre 2025.*

> Synthèse publique : le nom du mandant et ses données internes ont été retirés. Les chiffres ci-dessous proviennent uniquement de sources publiques.

---

## La question

L'entreprise utilise l'IA générative au quotidien (traduction, rédaction d'e-mails, aide au code, idéation, extraction d'informations), et la consommation augmente plus vite que le nombre d'utilisateurs, parce que les équipes se tournent vers des modèles « à raisonnement » plus gourmands.

**Comment évaluer, comparer et réduire la consommation énergétique de ces modèles sans perdre en efficacité ?**

## Méthode

1. **Trois profils de requêtes** représentatifs des usages réels : court (traduction, ~120 tokens), moyen (rédaction professionnelle, ~400 tokens, retenu comme référence) et long (analyse de document, ~4800 tokens).
2. **Comptage des tokens et calcul des coûts** pour chaque modèle (GPT-4.1, GPT-5, GPT-o3, Claude Sonnet 4, Gemini 2.5 Flash/Pro, Llama 3.3 70B, Mistral Medium), avec les tokenizers et les grilles tarifaires officielles des API.
3. **Estimation de l'énergie et du CO₂ par requête** à partir de benchmarks scientifiques sur l'inférence des LLM (*How Hungry is AI?*, *ML.ENERGY Benchmark*), qui tiennent compte des GPU et de la localisation des data centers.
4. **Deux comparaisons complémentaires** : LLM ou moteur de recherche classique, et cloud ou serveurs sur site (on-premise).

## Résultats clés

| Cas d'usage | Valeur ajoutée | Modèles recommandés | Impact par requête (~400 tokens) |
|---|---|---|---|
| Recherche factuelle | Faible | Moteur de recherche | ~0.30 Wh · ~0.20 gCO₂e |
| Communication & traduction | Moyenne | Llama 3.3 70B, GPT-5 mini | ~0.25–0.55 Wh · ~0.08–0.19 gCO₂e |
| Extraction & idéation | Élevée | Gemini 2.5 Flash, GPT-5, GPT-4.1… | ~0.67–2.5 Wh · ~0.15–0.84 gCO₂e |
| Génération de code | Très élevée | Claude Sonnet 4, GPT-o3 | ~1.04–1.5 Wh · ~0.35–0.46 gCO₂e |

- **L'impact dépend surtout du choix du modèle par rapport à la tâche**, plus que du nombre de requêtes.
- Pour une **simple recherche d'information**, un moteur de recherche est 2 à 4 fois plus sobre qu'un LLM. L'IA générative n'est utile que pour synthétiser, créer ou transformer de l'information.
- Pour le **code**, un modèle plus énergivore se justifie : Claude Sonnet 4 résout 72,7 % des problèmes de SWE-bench Verified, contre 54,6 % pour GPT-4.1. Moins d'allers-retours, c'est au final moins de requêtes.
- Le **cloud** des grands fournisseurs est en général plus efficace que des serveurs sur site (PUE d'environ 1.1–1.2, contre 1.5–2.0).

## Recommandations

1. **Utiliser par défaut les modèles légers** (« mini ») et réserver les modèles de raisonnement aux tâches complexes.
2. **Définir les cas où l'IA n'est pas nécessaire**, comme les recherches factuelles simples.
3. **Afficher un avertissement énergétique** dans les outils internes pour les requêtes longues, avec une suggestion de modèle plus léger.
4. **Former les collaborateurs** au fonctionnement des tokens et à l'écriture de prompts courts et précis.
5. **Mettre en place une gouvernance** : tableau de bord de la consommation de tokens par équipe, seuils d'alerte, revue trimestrielle.

## Mon rôle

- **Responsable communication** : interlocuteur principal du mandant, de l'enseignant et du groupe partenaire
- **Analyse des coûts** : comptage des tokens par modèle et calcul du coût par requête à partir des tarifs des API

---

*Principales sources publiques : Hu et al., ML.ENERGY Benchmark (2024) · Ren et al., Scientific Reports (2024) · International Energy Agency, Energy and AI (2025) · AWS Customer Carbon Footprint Tool · Planetoscope.*
