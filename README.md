# 📂 Organisateur Google Drive (IA)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Outil IA pour analyser, trier et dédoublonner des documents Google Drive**

Version: Août 2025 | Dominique S. Loyer

---

## 📋 Overview

Outil interactif utilisant l'Intelligence Artificielle pour gérer un grand volume de documents Google Drive:

- **Connexion OAuth 2.0**: Authentification sécurisée avec Google
- **Analyse de contenu**: Lecture et extraction des fichiers Google Docs
- **Dédoublonnage IA**: Identification des documents similaires basée sur le contenu
- **Résumés automatiques**: Génération de résumés via API Gemini
- **Rapports détaillés**: Export de synthèses thématiques

---

## 🚀 Quick Start

### Utilisation

1. **Ouvrir l'application**: Lancer `organisateur.html` dans un navigateur
2. **S'authentifier**: Cliquer sur "Se connecter avec Google"
3. **Analyser**: L'outil scanne automatiquement vos documents
4. **Résultats**: 
   - Consulter les **Documents Uniques**
   - Examiner les **Ensembles de Doublons**
   - Utiliser les suggestions de conservation

### Configuration

```javascript
// Dans organisateur.html
const API_KEY = "VOTRE_CLÉ_GOOGLE_API";
const CLIENT_ID = "VOTRE_CLIENT_ID_OAUTH";
```

---

## 📁 Project Structure

```
organisateur-GDRIVE/
├── README.md                    # Ce fichier
├── organisateur.html            # ⭐ Interface principale
├── organisateur2.html           # Version alternative
├── organisateur3.html           # Version améliorée
├── docColab_0408.html           # Documentation Colab
├── gdrive_090625.html           # Version juin 2025
├── regulateur_0508.html         # Module régulateur
├── Rapport_Analyse_Drive_*.txt  # Rapports générés
└── Organisateur_*.pdf           # Archives PDF
```

---

## 📊 Fonctionnalités

| Fonctionnalité | Description |
|----------------|-------------|
| Scan OAuth | Connexion sécurisée à Google Drive |
| Hash Analysis | Détection de doublons par empreinte |
| AI Summary | Résumés automatiques via Gemini |
| Theme Detection | Identification des thèmes (IA, Éthique, etc.) |
| Batch Export | Export des rapports en TXT/PDF |

---

## 🔧 APIs Utilisées

- **Google Drive API**: Accès en lecture aux fichiers
- **Gemini API**: Génération de résumés et analyse sémantique
- **pdf.js**: Lecture des fichiers PDF (optionnel)

---

## 🏷️ Citation

```bibtex
@software{loyer2025gdrive,
  author = {Loyer, Dominique S.},
  title = {Organisateur Google Drive: AI-Powered Document Management},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/DominiqueLoyer/organisateur-GDRIVE}
}
```

---

## 📜 License

MIT License
