# 🤖 CI/CD & Automatisation

Le projet **ProjetAPI** intègre un pipeline complet **CI/CD GitHub Actions** pour automatiser les contrôles qualité et les revues IA.

---

## 🧩 Objectif du pipeline

- Vérifier le linting et le typage (qualité du code)
- Bloquer les PR contenant des erreurs
- Automatiser la revue IA avec **Gemini**
- Envoyer des e-mails à l’équipe

---

## 🧪 Workflow 1 : CI de Base (`.github/workflows/ci.yml`)

### 🔹 Déclencheur :
Sur chaque **Pull Request** vers `develop`

### 🔹 Étapes :
1. **Setup** – installe Python  
2. **Linting** – `flake8 --max-line-length=100`  
3. **Type-check** – `mypy . --ignore-missing-imports`  
4. **Tests unitaires** *(optionnel)*  

### 🧠 Objectif :
Empêcher le merge d’une PR contenant des erreurs.  
Une CI rouge 🔴 bloque le merge.

---

## 🤖 Workflow 2 : Revue IA & Notification (`.github/workflows/llm-review.yml`)

### 🔹 Déclencheur :
Sur chaque **Pull Request** (`opened` ou `synchronize`) vers `develop`

### 🔹 Étapes :
1. Récupère le diff du code  
2. Envoie le diff à **Gemini API**  
3. Commente automatiquement la PR sur GitHub  
4. Envoie un e-mail de résumé à l’équipe  

### 🔹 Secrets requis :

| Secret | Description |
|--------|-------------|
| `GEMINI_API_KEY` | Clé API Gemini |
| `MAIL_USERNAME` | Adresse mail d’envoi |
| `MAIL_PASSWORD` | Mot de passe d’application |
| `TEAM_EMAIL_LIST` | Liste des mails des membres (séparés par des virgules) |

---

## 🔒 Règles de protection des branches

- `develop` : nécessite **2 approbations** et **tous les checks verts**
- `main` : reçoit uniquement les merges depuis `develop`

---

## ✅ Résultat attendu

Pipeline complet et automatisé :  
✅ CI passe → ✅ LLM Review → ✅ Merge autorisé  
🔁 Tout le processus est intégré et déclenché automatiquement à chaque PR.
