Parfait 👍, tu avances dans les briques plus avancées de **Puppet**.
Après avoir vu **classes**, **ressources**, **templates**, il est logique d’aborder les **External Node Classifiers (ENC)**.

---

# 🔹 Qu’est-ce qu’un ENC ?

Un **External Node Classifier (ENC)** est un **programme externe** que Puppet appelle pour déterminer :

* Les **classes** à appliquer à un nœud.
* Les **paramètres** à lui transmettre.

👉 Au lieu de déclarer les classes et paramètres directement dans `site.pp`, Puppet va déléguer cette décision à un **script externe** (Python, Ruby, YAML, JSON, etc.).

C’est une façon de **centraliser et automatiser** l’assignation des rôles.

---

# 🔹 Fonctionnement

1. Quand un **agent Puppet** contacte le **master**, ce dernier veut savoir :

   * Quelles classes appliquer.
   * Avec quels paramètres.

2. Puppet Master appelle le **ENC** :

   ```bash
   /etc/puppetlabs/puppet/node_enc mynode.example.com
   ```

3. L’ENC retourne un document **YAML** (ou JSON) avec la liste des classes et paramètres.

---

# 🔹 Format de sortie attendu

Un ENC doit toujours renvoyer :

* `classes` : les classes Puppet à appliquer.
* `parameters` : les variables de nœud.
* `environment` : (optionnel) l’environnement Puppet.

### Exemple sortie YAML d’un ENC :

```yaml
---
classes:
  - nginx
  - mysql
parameters:
  role: webserver
  datacenter: paris
environment: production
```

👉 Puppet applique ensuite automatiquement `nginx` et `mysql` sur le nœud.

---

# 🔹 Exemple simple d’ENC (script Python)

📂 `/usr/local/bin/enc.py`

```python
#!/usr/bin/env python3
import sys
node = sys.argv[1]

if node == "web01.example.com":
    print("""---
classes:
  - nginx
  - php
parameters:
  role: web
  datacenter: paris
environment: production
""")
elif node == "db01.example.com":
    print("""---
classes:
  - mysql
parameters:
  role: db
  datacenter: lyon
environment: production
""")
else:
    print("""---
classes:
  - base
parameters:
  role: generic
environment: development
""")
```

👉 Puppet Master appellera :

```bash
/usr/local/bin/enc.py web01.example.com
```

Et recevra le YAML correspondant.

---

# 🔹 Configuration du Puppet Master pour ENC

Dans `puppet.conf` :

```ini
[master]
node_terminus = exec
external_nodes = /usr/local/bin/enc.py
```

👉 Ici, Puppet utilise `exec` comme terminus (couche finale) et exécute le script ENC.

---

# 🔹 Exemple d’usage concret

Sans ENC :

```puppet
# site.pp
node 'web01.example.com' {
  include nginx
  include php
}
```

Avec ENC :

* `site.pp` reste **vide** (ou minimal).
* Le script ENC fournit les classes dynamiquement.
* Tu peux brancher l’ENC sur une **base de données**, un **CMDB**, ou un **outil externe** (Foreman, Puppet Enterprise, etc.).

---

# 🔹 Outils ENC existants

* **The Foreman** : interface web qui sert d’ENC pour Puppet (gestion des rôles, inventory, provisioning).
* **Puppet Enterprise Console** : ENC natif.
* Scripts maison (Python, Ruby, Bash, YAML statique…).

---

# 🔹 Avantages

✅ Centralisation des rôles et classes.
✅ Dynamique (peut être connecté à une DB ou API).
✅ Évite de maintenir des `site.pp` énormes.
✅ Intégrable avec d’autres outils (Foreman, Rundeck, Ansible Tower, etc.).

---

# 🔹 Résumé

* **ENC = External Node Classifier**.
* Sert à **définir dynamiquement** les classes, paramètres, environnements pour chaque nœud.
* Retourne un **YAML** ou **JSON** à Puppet.
* Se configure via `puppet.conf` avec `node_terminus = exec`.
* Peut être un simple script ou un outil complet (Foreman, Puppet Enterprise).

---

👉 Veux-tu que je te prépare un **TP pratique** avec :

1. Un `site.pp` minimal.
2. Un ENC en Python ou YAML.
3. Un test avec deux VMs (web01 et db01) qui reçoivent automatiquement **des classes différentes** via l’ENC ?
