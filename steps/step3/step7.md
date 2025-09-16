Excellent 👍, on continue bien le fil logique.
Tu as vu : **principes de codage → environnements → classes**.
Maintenant : **les ressources** (cœur de Puppet) et **comment elles s’organisent**.

---

# 🔹 Qu’est-ce qu’une ressource dans Puppet ?

* **Unité de base** de Puppet : un package, un fichier, un service, un user, etc.
* Définie dans un **type** (ex. `package`, `file`, `service`).
* Déclarée dans un manifeste `.pp`.
* Puppet gère l’**état désiré** : idempotence → applique uniquement si nécessaire.

👉 Exemple simple :

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure => running,
  enable => true,
}
```

---

# 🔹 Structure d’une ressource

Syntaxe générale :

```puppet
type { 'title':
  attribute => value,
  attribute => value,
}
```

* **type** : catégorie (package, file, user, service…).
* **title** : identifiant unique de la ressource.
* **attribute/value** : propriétés à appliquer.

---

# 🔹 Types de ressources les plus utilisés

### 📦 `package`

Installer/désinstaller un paquet :

```puppet
package { 'httpd':
  ensure => latest,
}
```

### 📂 `file`

Créer un fichier, répertoire ou lien :

```puppet
file { '/etc/motd':
  ensure  => file,
  content => "Bienvenue sur le serveur !\n",
}
```

### 🔄 `service`

Gérer un service système :

```puppet
service { 'sshd':
  ensure => running,
  enable => true,
}
```

### 👤 `user` et `group`

Gérer des utilisateurs/groupes :

```puppet
user { 'alice':
  ensure     => present,
  uid        => 1001,
  gid        => 'users',
  home       => '/home/alice',
  managehome => true,
}
```

---

# 🔹 Relations entre ressources

On peut définir des **dépendances** pour l’ordre d’application.

### `require`

```puppet
service { 'nginx':
  ensure => running,
  require => Package['nginx'],
}
```

### `before`

```puppet
package { 'nginx':
  ensure => installed,
  before => Service['nginx'],
}
```

### `notify`

```puppet
file { '/etc/nginx/nginx.conf':
  ensure  => file,
  content => template('nginx/nginx.conf.erb'),
  notify  => Service['nginx'],   # redémarre le service si modif
}
```

### `subscribe`

```puppet
service { 'nginx':
  ensure    => running,
  subscribe => File['/etc/nginx/nginx.conf'],
}
```

---

# 🔹 Organisation des ressources

Les ressources seules deviennent vite illisibles → on organise :

1. **Dans des classes**

   ```puppet
   class nginx {
     package { 'nginx': ensure => installed }
     service { 'nginx': ensure => running, enable => true }
   }
   ```

2. **Dans des modules**
   Modules = regroupement de classes et fichiers.

   ```
   nginx/
   ├── manifests/init.pp
   ├── templates/nginx.conf.erb
   └── files/index.html
   ```

3. **Dans des environnements**

   ```
   /etc/puppetlabs/code/environments/production/modules/
   /etc/puppetlabs/code/environments/development/modules/
   ```

---

# 🔹 Exemple complet

Organisation hiérarchisée :

### `nginx/manifests/init.pp`

```puppet
class nginx {
  package { 'nginx': ensure => installed }

  file { '/var/www/html/index.html':
    ensure  => file,
    content => "<h1>Bienvenue !</h1>\n",
  }

  service { 'nginx':
    ensure    => running,
    enable    => true,
    subscribe => File['/var/www/html/index.html'],
  }
}
```

### `site.pp`

```puppet
node 'web01.example.com' {
  include nginx
}
```

---

# 🔹 Résumé

* **Ressource** = unité de configuration Puppet (package, file, service, user…).
* Chaque ressource a un **type**, un **titre** et des **attributs**.
* On définit des **relations** (`before`, `require`, `notify`, `subscribe`) pour gérer l’ordre et les dépendances.
* L’**organisation** se fait dans des **classes**, des **modules**, et des **environnements**.

---

👉 Veux-tu que je t’écrive un **TP pratique pas à pas** où tu commences avec 3 ressources brutes (`package`, `file`, `service`), puis tu les organises **en classe**, puis **en module**, pour bien voir la différence ?
