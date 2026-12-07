# Cyber TPRM Platform
**Projet de portfolio GRC · Python · Streamlit · SQLite · 20 fournisseurs fictifs**

Un tableau Excel ne suffit pas toujours à savoir quel fournisseur revoir en premier, quelle preuve demander et quand une action est réellement clôturée. Ce projet simule ce suivi, de l’inventaire au reporting.

**[Télécharger le projet complet (ZIP)](Cyber-TPRM-Platform.zip)**, puis décompresser l’archive. Elle contient `app.py`, les modules Python, les tests, les 20 fournisseurs, le questionnaire Excel, la documentation et le kit Power BI.

## Démarrage local (Python 3.11 ou 3.12)
Dans le répertoire contenant `app.py` :
```bash
python -m venv .venv
# Windows PowerShell : .venv\Scripts\Activate.ps1
# macOS / Linux : source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py --server.address localhost
```
Le premier lancement charge automatiquement la simulation dans `runtime/demo.sqlite3`. Rien n’est envoyé hors de l’application. Pour repartir d’une base fraîche sans effacer l’ancienne, définir `TPRM_DB` vers un nouveau fichier avant de relancer. Sur un hébergement partagé, cette version sans compte utilisateur ne doit pas recevoir de données réelles.

## Démo pour un entretien (2 minutes)
1. Ouvrir le tableau de bord, filtrer **Critique**, puis expliquer pourquoi ce niveau ne veut pas dire « non conforme ».
2. Dans **Évaluations**, sélectionner **F01**, consulter les réponses, puis saisir une nouvelle évaluation. Montrer la différence entre « Oui » déclaré et « Oui » avec une référence documentaire.
3. Dans **Remédiation**, essayer de clôturer une action : la référence de la preuve est obligatoire.
4. Dans **Rapports et alertes**, exporter le registre et le rapport. La date de référence détermine les actions classées en retard.

## Fonctionnalités
- Inventaire, questionnaire à huit contrôles, historique et calcul du risque inhérent et résiduel.
- Cartographie probabilité × impact, RTO/RPO, suivi des tests PCA/PRA, actions correctives avec preuve.
- Correspondances pédagogiques ISO/IEC 27001, DORA, RGPD et NIS2.
- Aide à la revue par règles explicites, **sans LLM ni API** ; les preuves et les décisions restent sous revue humaine.
- Alertes internes et exports Markdown/CSV. Aucune notification n’est envoyée par e-mail.
- Questionnaire Excel dans `questionnaires/`. Kit d’import et mesures pour Power BI dans `dashboards/` ; aucun fichier PBIX natif n’est fourni.

## Vérification et export sans interface
```bash
python -m pytest -q
python -m scripts.generate_report --date 2026-12-07
```
La documentation de la méthode, de la politique TPRM et de la remédiation se trouve dans le dossier `documentation/` de l’archive.

**Limites** : simulation sur données fictives, ni audit, ni attestation de conformité.
