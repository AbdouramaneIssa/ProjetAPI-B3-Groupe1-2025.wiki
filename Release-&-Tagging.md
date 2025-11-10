---
### 🏷️ Page 4 — **Release & Tagging**

Cette page décrit comment créer la **release finale v1.0.0** du projet.

---

## 🧩 Étapes

### 1️⃣ Fusionner toutes les features dans `develop`

Toutes les branches `feature/*` doivent être **mergées dans `develop`**.

---

### 2️⃣ Créer une PR de `develop` vers `main`

- **Base** : `main`  
- **Compare** : `develop`  
- **Titre** : `Release v1.0.0 – Version stable`  
- **Type de merge** : **Merge Commit** *(pas de squash)*

> Une fois la PR approuvée et mergée.

---

### 3️⃣ Créer le tag

```bash
# 1. Se positionner sur main
git checkout main

# 2. Mettre à jour localement
git pull origin main

# 3. Créer le tag
git tag v1.0.0

# 4. Pousser le tag
git push origin v1.0.0