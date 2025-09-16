Très bonne question 👌.
Après avoir vu **classes**, **ressources**, **templates**, **ENC**, on arrive au **cœur de l’organisation dans Puppet** : **les modules**.

---

# 🔹 Définition

Un **module Puppet** est une **unité réutilisable de code** qui regroupe :

* des **classes**,
* des **définitions de ressources**,
* des **templates**,
* des **fichiers statiques**,
* de la **documentation**,
* des **tests** éventuels.

👉 C’est l’**unité standard de distribution** de code Puppet (comme une “librairie”).
👉 Les modules sont faits pour être **réutilisés, partagés** (ex : Puppet Forge) et **organiser ton code** proprement.

---

# 🔹 Structure d’un module

Un module a une arborescence standard (dans `/etc/puppetlabs/code/environments/production/modules/` par ex.) :

```
nginx/                     # Nom du module
├── manifests/             # Définit les classes et définitions
│   └── init.pp            # Classe principale : nginx
├── templates/             # Templates ERB/EPP
│   └── nginx.conf.epp
├── files/                 # Fichiers statiques
│   └── index.html
├── lib/                   # Fonctions personnalisées Ruby
├── facts.d/               # Faits personnalisés (Facter)
├── examples/              # Exemples d'utilisation
├── metadata.json          # Métadonnées du module (Forge)
└── README.md              # Documentation
```

---

# 🔹 Exemple de module `nginx`

### 📂 `manifests/init.pp`

```puppet
class nginx {
  package { 'nginx': ensure => installed }

  file { '/etc/nginx/nginx.conf':
    ensure  => file,
    content => epp('nginx/nginx.conf.epp'),
    notify  => Service['nginx'],
  }

  service { 'nginx':
    ensure => running,
    enable => true,
  }
}
```

### 📂 `templates/nginx.conf.epp`

```epp
worker_processes <%= $facts['processors']['count'] %>;

events {
  worker_connections 1024;
}

http {
  server {
    listen 80;
    server_name <%= $facts['networking']['fqdn'] %>;
    root /var/www/html;
  }
}
```

### 📂 `files/index.html`

```html
<h1>Hello from Puppet Nginx module</h1>
```

---

# 🔹 Déploiement d’un module

## 1. Dans un `site.pp`

```puppet
node 'web01.example.com' {
  include nginx
}
```

## 2. Installation depuis Puppet Forge

```bash
puppet module install puppet-nginx
```

👉 Cela télécharge un module déjà packagé par la communauté.

---

# 🔹 Avantages des modules

✅ Organisation claire du code.
✅ Réutilisation (partage interne ou Puppet Forge).
✅ Gestion plus simple de grandes infrastructures.
✅ Standard reconnu (tout le monde structure ses modules pareil).

---

# 🔹 Résumé

* Un **module Puppet** = un dossier structuré qui contient tout le nécessaire pour gérer une application ou un service.
* Contient : **manifests**, **files**, **templates**, **metadata.json**.
* La **classe principale** est définie dans `manifests/init.pp`.
* Les modules permettent la **réutilisation** et la **distribution** du code Puppet (Forge, Git, interne).

---

👉 Veux-tu que je prépare un **TP complet** pas à pas pour créer ton propre module `apache` (installation + config + service + template), puis l’utiliser dans `site.pp` ?
