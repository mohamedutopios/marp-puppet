Parfait 👍, après les modules, PDK et IDE, il est temps d’aborder **Hiera**, qui est le moteur de **gestion des données** dans Puppet.

---

# 🔹 Qu’est-ce que Hiera ?

* **Hiera** est le **moteur de gestion des données** de Puppet.
* Son but : **séparer la logique (code Puppet)** des **données de configuration**.
* Au lieu de mettre les valeurs en dur dans tes manifestes, tu les mets dans des **fichiers YAML**, et Puppet va les chercher avec `lookup()`.

👉 C’est ce qu’on appelle le **data separation**.

---

# 🔹 Exemple sans Hiera

Manifeste classique avec paramètres en dur :

```puppet
class apache {
  package { 'httpd':
    ensure => installed,
  }

  file { '/var/www/html/index.html':
    ensure  => file,
    content => 'Bienvenue sur mon site !',
  }
}
```

👉 Ici, si tu veux un message différent en **prod** et en **dev**, tu dois modifier le code.

---

# 🔹 Exemple avec Hiera

1. Tu écris tes **données** dans un fichier YAML.
2. Tu appelles ces données dans Puppet avec `lookup()`.

---

## 📂 1. Configuration Hiera

Fichier principal : `/etc/puppetlabs/puppet/hiera.yaml`

Exemple :

```yaml
version: 5
hierarchy:
  - name: "Per-node data"
    path: "nodes/%{trusted.certname}.yaml"
  - name: "Per-environment data"
    path: "env/%{environment}.yaml"
  - name: "Common data"
    path: "common.yaml"
defaults:
  datadir: data
  data_hash: yaml_data
```

👉 Ici :

* Puppet va chercher les données dans `data/nodes/<fqdn>.yaml`,
* puis dans `data/env/<environment>.yaml`,
* puis dans `data/common.yaml`.

---

## 📂 2. Exemple de fichiers Hiera

`data/common.yaml` :

```yaml
apache::welcome_message: "Bienvenue sur le serveur par défaut"
```

`data/env/production.yaml` :

```yaml
apache::welcome_message: "Bienvenue en PROD"
```

`data/env/development.yaml` :

```yaml
apache::welcome_message: "Bienvenue en DEV"
```

---

## 📂 3. Classe Puppet utilisant Hiera

```puppet
class apache {
  package { 'httpd':
    ensure => installed,
  }

  file { '/var/www/html/index.html':
    ensure  => file,
    content => lookup('apache::welcome_message'),
  }
}
```

👉 Puppet va automatiquement chercher `apache::welcome_message` dans la hiérarchie Hiera.

---

# 🔹 Types de hiérarchie Hiera

* **Par nœud** → données propres à une machine.
* **Par environnement** → données différentes en prod/dev.
* **Par rôle** → webserver, dbserver, etc.
* **Commune** → données par défaut.

---

# 🔹 Commandes utiles

Tester une recherche Hiera en CLI :

```bash
puppet lookup apache::welcome_message
```

Avec un nœud donné :

```bash
puppet lookup apache::welcome_message --node web01.example.com --environment production
```

---

# 🔹 Avantages de Hiera

✅ Séparation du **code Puppet** et des **données**.
✅ Réutilisation des classes sans modifier le code.
✅ Gestion **multi-environnements** (dev, test, prod).
✅ Données hiérarchiques (priorités selon node/env/commun).
✅ Supporte **YAML, JSON, eyaml (crypté)** pour la sécurité.

---

# 🔹 Exemple concret : mot de passe crypté

Avec **eyaml**, tu peux stocker des secrets chiffrés :

```yaml
mysql::root_password: >
  ENC[PKCS7,MIIByT...]
```

👉 Puppet déchiffre à la volée avec la clé privée.

---

✅ **Résumé**

* **Hiera = moteur de données de Puppet**.
* Configuré via `hiera.yaml`.
* Utilise `lookup()` pour récupérer les données.
* Permet la **séparation code/données**, la hiérarchie (node/env/common), et la gestion des secrets.

---

👉 Veux-tu que je prépare un **TP pratique complet** avec Hiera, où tu crées une hiérarchie (common/dev/prod), un module `apache` qui lit un message depuis Hiera, et tu testes le rendu différent selon l’environnement ?
