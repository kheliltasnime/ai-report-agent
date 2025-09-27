# 📊 Workflow n8n – Génération Automatisée de Rapports Énergétiques

## 📖 Aperçu
Ce projet implémente un **workflow automatisé avec n8n** permettant de générer et de distribuer des rapports énergétiques en temps réel.  
Il intègre des services de reconnaissance vocale, d’analyse en langage naturel et d’APIs métiers afin d’offrir une expérience fluide via **Telegram**.

L’utilisateur peut demander un rapport par **texte** ou **message vocal**, et reçoit automatiquement un **rapport PDF détaillé** contenant :
- Consommation totale (kWh)  
- Moyenne quotidienne (kWh/jour)  
- Coût total (€)  
- Empreinte carbone (kg CO₂)  
- Analyses et projections  

---

## 🏗️ Architecture Fonctionnelle

```mermaid
flowchart TD
    A[Utilisateur Telegram] -->|Texte/Audio| B[Telegram Bot]
    B --> C[Workflow n8n]
    C --> D[Wit.ai - Speech to Text]
    C --> E[OpenRouter - NLP Parsing]
    C --> F[SFM Connect API - Données Énergétiques]
    C --> G[PDFShift - Génération PDF]
    G --> H[Rapport PDF]
    H -->|Envoi Automatique| A
```

---

## ⚙️ Composants Principaux

### 1. **Acquisition des Requêtes**
- **Telegram Trigger** : réception des messages texte ou audio.
- **Wit.ai** : transcription des fichiers vocaux en texte.

### 2. **Analyse des Intentions**
- **OpenRouter (Claude 3.5 Sonnet)** : extraction des entités (site, période, type de rapport, action).
- **Code2 & Code3** : normalisation des données et calcul des plages de dates (gestion des semaines, mois, trimestres, semestres, années, expressions comme *"dernière semaine"* ou *"juillet 2024"*).

### 3. **Récupération des Données**
- **SFM Connect API** : interrogation des données énergétiques selon les paramètres détectés.
- **Code5 & Code6** : mappage des sites, extraction des indicateurs, calcul de résumés.

### 4. **Génération du Rapport**
- **HTML Node** : mise en page professionnelle avec logo, tableaux et analyses.
- **PDFShift API** : conversion en PDF prêt à l’envoi.

### 5. **Distribution**
- **Telegram Node (Send Document)** : envoi du rapport PDF directement à l’utilisateur.

---

## 🔑 Prérequis

- **Instance n8n** (auto-hébergée ou cloud).  
- **Credentials API** configurés :
  - Telegram Bot API Token
  - Wit.ai Access Token
  - OpenRouter API Key
  - PDFShift API Key
  - Accès API SFM Connect

---

## 📂 Structure du Workflow

- `Telegram Trigger` → Entrée utilisateur  
- `If + Code` → Vérification et extraction des fichiers audio  
- `HTTP Request (Telegram API)` → Téléchargement audio  
- `HTTP Request (Wit.ai)` → Transcription  
- `HTTP Request (OpenRouter)` → Analyse sémantique  
- `Code2 / Code3 / Code4` → Calcul et validation des dates  
- `HTTP Request (SFM Connect)` → Récupération des données énergétiques  
- `Code6 + HTML` → Génération du rapport  
- `HTTP Request (PDFShift)` → Conversion PDF  
- `Telegram (Send Document)` → Transmission du rapport  

---

## ▶️ Déploiement

1. **Importer** le fichier `My workflow (16).json` dans n8n.  
2. **Configurer les credentials** requis dans `Settings > Credentials`.  
3. **Activer le workflow**.  
4. Depuis Telegram, envoyer une requête :  
   - Exemple texte :  
     ```
     Rapport de consommation électrique à Tunis pour le mois de juillet 2024
     ```
   - Exemple vocal : *"Donne-moi le rapport d’énergie pour la semaine dernière à Tunis"*.  
5. Le bot retourne un **rapport PDF** formaté.  

---

## 📑 Exemple de Rapport

- **Site** : Tunis  
- **Période** : 01/09/2025 → 30/09/2025 (30 jours)  
- **Consommation totale** : 12 345 kWh  
- **Moyenne quotidienne** : 411 kWh  
- **Coût total** : 2 345 €  
- **Empreinte carbone** : 4 567 kg CO₂  
- **Résumé** : « Consommation stable avec légère hausse de 3 % par rapport au mois précédent. »  

---

## 🔮 Évolutions Possibles
- Ajout de **seuils d’alerte** pour détection d’anomalies de consommation.  
- Support **multi-langue** (FR/EN/AR).  
- Génération de **dashboards interactifs** (Grafana / Power BI).  
- Stockage des rapports dans **S3 / Google Drive**.  

---

## 📜 Licence
Projet destiné à un usage interne / professionnel.  
Droits réservés © 2025.  
