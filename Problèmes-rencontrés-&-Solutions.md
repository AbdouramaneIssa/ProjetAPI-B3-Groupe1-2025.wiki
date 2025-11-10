# 🐞 Problèmes rencontrés & Solutions

Cette page répertorie les principales erreurs, difficultés et solutions rencontrées lors du développement et de la mise en place du pipeline CI/CD du projet **ProjetAPI – Gestion des Projets Étudiants**.

---

## ⚠️ 1️⃣ Erreurs de typage et de linting (mypy / flake8)

### 🔹 Symptôme :

### 🔹 Cause :
Des fonctions étaient redéfinies avec des signatures différentes, ou des imports de classes comme `Project` et `ProjectCreate` entraient en conflit.

### 🔹 Solution :
- Supprimer les redéfinitions inutiles dans `main.py`
- Corriger les signatures de fonction dans `db.py` et `schemas.py`
- Relancer les vérifications :
  ```bash
  mypy . --ignore-missing-imports
  flake8
  fatal: origin/develop...HEAD: no merge base
  Error: Process completed with exit code 128.

