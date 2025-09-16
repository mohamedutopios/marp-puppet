Parfait 👍, tu veux maintenant creuser la **notion de classes** dans Puppet.
C’est un concept fondamental pour organiser et réutiliser ton code de manière propre, en lien direct avec les principes **KISS** et **DRY** qu’on a vus.

---

# 🔹 Qu’est-ce qu’une classe dans Puppet ?

* Une **classe** est un **bloc réutilisable** de code Puppet.
* Elle regroupe des **ressources** (packages, fichiers, services, utilisateurs, etc.) qui vont ensemble.
* Elle peut être **incluse** dans un manifeste, assignée à un **nœud** ou utilisée dans un **module**.

👉 Objectif : éviter la répétition, améliorer la lisibilité et simplifier la gestion.

---

# 🔹 Syntaxe de base

```puppet
class nginx {
  package { 'nginx':
    ensure => installed,
  }

  service { 'nginx':
    ensure => running,
    enable => true,
  }
}

# Utilisation
include nginx
```

---

# 🔹 Déclaration avec paramètres

Une classe peut recevoir des **paramètres** pour la rendre flexible.

```puppet
class nginx (
  String $package_name = 'nginx',
  String $service_name = 'nginx',
) {
  package { $package_name:
    ensure => installed,
  }

  service { $service_name:
    ensure => running,
    enable => true,
  }
}

# Utilisation
class { 'nginx':
  package_name => 'nginx-light',
}
```

👉 Ici, tu peux surcharger les paramètres lors de l’appel.

---

# 🔹 Inclusion d’une classe

* `include` : appelle la classe une seule fois, ne passe pas de paramètres.
* `require` : comme `include`, mais garantit que la classe est appliquée avant une autre ressource.
* `contain` : confine les ressources de la classe (meilleure isolation).
* `class { '...' : ... }` : déclaration explicite avec paramètres.

Exemples :

```puppet
include nginx
require nginx
contain nginx

class { 'nginx':
  package_name => 'nginx-full',
}
```

---

# 🔹 Organisation en modules

Une **classe** est souvent définie dans un **module Puppet**.
Arborescence typique pour un module `nginx` :

```
nginx/
├── manifests/
│   ├── init.pp        # contient la classe principale nginx
│   ├── install.pp     # sous-classe pour l’installation
│   ├── config.pp      # sous-classe pour la configuration
│   └── service.pp     # sous-classe pour le service
└── templates/
    └── nginx.conf.erb
```

### Exemple : `nginx/manifests/init.pp`

```puppet
class nginx {
  contain nginx::install
  contain nginx::config
  contain nginx::service
}
```

### Exemple : `nginx/manifests/install.pp`

```puppet
class nginx::install {
  package { 'nginx': ensure => installed }
}
```

### Exemple : `nginx/manifests/config.pp`

```puppet
class nginx::config {
  file { '/etc/nginx/nginx.conf':
    ensure  => file,
    content => template('nginx/nginx.conf.erb'),
    notify  => Service['nginx'],
  }
}
```

### Exemple : `nginx/manifests/service.pp`

```puppet
class nginx::service {
  service { 'nginx':
    ensure => running,
    enable => true,
  }
}
```

👉 Cela permet une **structure claire et modulaire**.

---

# 🔹 Assignation de classes aux nœuds

Dans ton **`site.pp`** :

```puppet
node 'web01.example.com' {
  include nginx
}

node 'db01.example.com' {
  include mysql
}
```

---

# 🔹 En résumé

* Une **classe** = un bloc de configuration réutilisable.
* Peut être **paramétrée**.
* Se déclare avec `class { 'name': }`, `include`, `require` ou `contain`.
* S’organise dans un **module** avec des sous-classes.
* Permet de factoriser et de gérer les rôles des machines.

---

👉 Veux-tu que je te prépare un **TP complet** où tu crées un module `apache` avec une classe principale et des sous-classes (`install`, `config`, `service`) + un `site.pp` qui assigne différemment **apache** et **nginx** selon les nœuds ?
