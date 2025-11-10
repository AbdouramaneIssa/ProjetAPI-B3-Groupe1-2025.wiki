# Installation & Lancement

Cette page explique comment installer et exécuter le projet **ProjetAPI – Gestion des Projets Étudiants** en local.

## Prérequis

Avant de commencer, assure-toi d’avoir :

- **Python 3.10+**
- **pip** (gestionnaire de paquets)
- **Git**
- Un éditeur (VS Code recommandé)

---

## Étapes complètes (Terminal)

```bash
# 1. Cloner le projet
git clone https://github.com/AbdouramaneIssa/ProjetAPI-B3-Groupe1-2025.git
cd ProjetAPI-B3-Groupe1-2025

# 2. Créer et activer l’environnement virtuel
# ── Windows (PowerShell)
python -m venv venv
.\venv\Scripts\activate

# ── macOS / Linux
python3 -m venv venv
source venv/bin/activate

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Lancer le serveur FastAPI
uvicorn main:app --reload