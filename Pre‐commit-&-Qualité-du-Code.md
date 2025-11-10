# 🧹 Pre-commit & Qualité du Code

Le projet utilise **Pre-commit** pour garantir une qualité de code constante avant chaque commit.

---

## 🔍 Qu’est-ce que pre-commit ?

C’est un outil qui exécute des vérifications automatiques avant le commit.  
Il empêche d’envoyer du code mal formaté ou avec des erreurs.

---

## ⚙️ Installation & Configuration

```bash
# 1. Installer pre-commit
pip install pre-commit

# 2. Activer les hooks dans le dépôt
pre-commit install
# 3.🚀 Lancer les vérifications manuellement
pre-commit run --all-files